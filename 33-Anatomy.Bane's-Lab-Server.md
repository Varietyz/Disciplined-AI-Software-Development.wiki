# Bane's Lab Server — Anatomy — Bane's Lab

> A member holding 56 files, 1517 lines of code, 813 definitions and 447 call edges.

Canonical: https://banes-lab.com/anatomy/server

# The Anatomy

Source trees, walks and definitions

# Bane's Lab Server

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/banes-lab.server)

## Files

- [root](#folder-server)

- [configuration](#folder-server-configuration)

- [configs](#folder-server-configuration-configs)

- [nginx.config.conf](#file-server-configuration-configs-nginx-config-conf)
- [site.config.conf](#file-server-configuration-configs-site-config-conf)
- [runtime](#folder-server-runtime)

- [backups](#folder-server-runtime-backups)

- [banes-lab-2026-09-19-15-23-35.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-23-35-backup-conf)
- [banes-lab-2026-09-19-15-24-38.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-24-38-backup-conf)
- [banes-lab-2026-09-19-15-31-15.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-31-15-backup-conf)
- [banes-lab-2026-09-19-15-40-29.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-40-29-backup-conf)
- [banes-lab-2026-09-19-17-41-55.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-17-41-55-backup-conf)
- [banes-lab-2026-09-19-18-06-41.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-18-06-41-backup-conf)
- [banes-lab-2026-09-19-20-46-52.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-20-46-52-backup-conf)
- [banes-lab-2026-09-19-20-53-02.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-20-53-02-backup-conf)
- [banes-lab-2026-09-19-21-03-24.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-21-03-24-backup-conf)
- [banes-lab-2026-09-19-21-04-16.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-21-04-16-backup-conf)
- [banes-lab-2026-09-19-21-21-09.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-21-21-09-backup-conf)
- [banes-lab-2026-09-19-22-14-46.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-22-14-46-backup-conf)
- [banes-lab-2026-09-21-09-44-16.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-21-09-44-16-backup-conf)
- [banes-lab-2026-09-21-09-45-02.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-21-09-45-02-backup-conf)
- [banes-lab-2026-09-22-00-19-18.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-22-00-19-18-backup-conf)
- [banes-lab-2026-09-22-03-01-52.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-22-03-01-52-backup-conf)
- [banes-lab-2026-09-22-10-13-38.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-22-10-13-38-backup-conf)
- [banes-lab-2026-09-23-00-46-55.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-23-00-46-55-backup-conf)
- [banes-lab-2026-09-24-18-28-08.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-24-18-28-08-backup-conf)
- [banes-lab-2026-09-25-00-28-00.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-00-28-00-backup-conf)
- [banes-lab-2026-09-25-02-02-44.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-02-44-backup-conf)
- [banes-lab-2026-09-25-02-26-41.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-26-41-backup-conf)
- [banes-lab-2026-09-25-02-33-28.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-33-28-backup-conf)
- [banes-lab-2026-09-25-02-33-33.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-33-33-backup-conf)
- [banes-lab-2026-09-25-02-35-19.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-35-19-backup-conf)
- [banes-lab-2026-09-25-02-36-07.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-36-07-backup-conf)
- [banes-lab-2026-09-25-02-58-39.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-58-39-backup-conf)
- [banes-lab-2026-09-25-21-07-52.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-21-07-52-backup-conf)
- [banes-lab-2026-09-28-00-59-24.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-28-00-59-24-backup-conf)
- [banes-lab-2026-09-28-02-27-30.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-28-02-27-30-backup-conf)
- [banes-lab-2026-09-30-02-41-05.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-30-02-41-05-backup-conf)
- [banes-lab-2026-09-30-02-45-10.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-30-02-45-10-backup-conf)
- [banes-lab-2026-09-30-02-46-41.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-30-02-46-41-backup-conf)
- [banes-lab-2026-10-03-00-57-03.backup.conf](#file-server-runtime-backups-banes-lab-2026-10-03-00-57-03-backup-conf)
- [banes-lab-2026-10-05-10-13-39.backup.conf](#file-server-runtime-backups-banes-lab-2026-10-05-10-13-39-backup-conf)
- [banes-lab-backup_2026-09-28-01-45-23.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-09-28-01-45-23-backup-tgz)
- [banes-lab-backup_2026-09-30-03-03-14.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-09-30-03-03-14-backup-tgz)
- [banes-lab-backup_2026-10-02-03-32-20.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-10-02-03-32-20-backup-tgz)
- [banes-lab-backup_2026-10-03-00-43-33.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-10-03-00-43-33-backup-tgz)
- [banes-lab-backup_2026-10-03-00-55-03.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-10-03-00-55-03-backup-tgz)
- [catalog-2026-09-30-02-45-10.backup.js](#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
- [catalog-2026-09-30-02-46-41.backup.js](#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
- [catalog-2026-10-03-00-57-03.backup.js](#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
- [catalog-2026-10-05-10-13-39.backup.js](#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
- [nginx-2026-09-30-02-45-10.backup.conf](#file-server-runtime-backups-nginx-2026-09-30-02-45-10-backup-conf)
- [nginx-2026-09-30-02-46-41.backup.conf](#file-server-runtime-backups-nginx-2026-09-30-02-46-41-backup-conf)
- [nginx-2026-10-03-00-57-03.backup.conf](#file-server-runtime-backups-nginx-2026-10-03-00-57-03-backup-conf)
- [nginx-2026-10-05-10-13-39.backup.conf](#file-server-runtime-backups-nginx-2026-10-05-10-13-39-backup-conf)
- [entrypoints](#folder-server-runtime-entrypoints)

- [catalog.entrypoint.ts](#file-server-runtime-entrypoints-catalog-entrypoint-ts)
- [_manifest.json](#file-server-manifest-json)
- [package.json](#file-server-package-json)
- [README.md](#file-server-readme-md)
- [tsconfig.json](#file-server-tsconfig-json)
- [tsconfig.base.json](#file-server-tsconfig-base-json)

## root

A **member** holding **56** files, **1517** lines of code, **813** definitions and **447** call edges.

### Stats

Files 56

Lines of code 1517

Blank lines 239

Bytes 881645450

Definitions 813

Exported 0

Callable 319

Call edges 447

isolated flow 527

entry flow 117

leaf flow 94

relay flow 75

Findings no anomalies

### Folders

[configuration](#folder-server-configuration)

A **container** holding **2** files, **418** lines of code, **0** definitions and **0** call edges.

[runtime](#folder-server-runtime)

A **container** holding **49** files, **872** lines of code, **813** definitions and **447** call edges.

### Files

[_manifest.json](#file-server-manifest-json)

- outside the naming grammar
- 90 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-server-package-json)

- outside the naming grammar
- 8 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-server-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 82 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-server-tsconfig-json)

- outside the naming grammar
- 11 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-server-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-server)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 90

Blank lines 0

Bytes 9448

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aedb46f6db744006bca4d3a766a0dfc2f492f4122233f32fb7a2bfcab99b4e27.generated.txt)

[root](#folder-server)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 8

Blank lines 0

Bytes 294

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.25009452efdc6c6b61ea014a765be4b16f431e055e9f5156567df1a986cb201e.generated.txt)

[root](#folder-server)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 82

Blank lines 51

Bytes 8982

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 14

Mermaid blocks 0

Path references 16

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.0272d8addb4832a3d690e77ee6cc6560c4387d571b7f6c28d5e402a98489549b.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0272d8addb4832a3d690e77ee6cc6560c4387d571b7f6c28d5e402a98489549b.generated.txt)

[root](#folder-server)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 11

Blank lines 0

Bytes 246

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.82aff5d0220fc739e41a364a23ca1be3e4222120599edd726747ba63f8cb6615.generated.txt)

[root](#folder-server)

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

[root](#folder-server)

## configuration

A **container** holding **2** files, **418** lines of code, **0** definitions and **0** call edges.

### Stats

Files 2

Lines of code 418

Blank lines 74

Bytes 17945

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[configs](#folder-server-configuration-configs)

A **concern** on the **infrastructure** layer holding **2** files, **418** lines of code, **0** definitions and **0** call edges.

[root](#folder-server) [configuration](#folder-server-configuration)

## configs

A **concern** on the **infrastructure** layer holding **2** files, **418** lines of code, **0** definitions and **0** call edges.

### Stats

Files 2

Lines of code 418

Blank lines 74

Bytes 17945

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[nginx.config.conf](#file-server-configuration-configs-nginx-config-conf)

- Subject: nginx
- Concern: config
- Layer: infrastructure
- 82 lines of code
- 0 definitions
- 0 call edges

[site.config.conf](#file-server-configuration-configs-site-config-conf)

- Subject: site
- Concern: config
- Layer: infrastructure
- 336 lines of code
- 0 definitions
- 0 call edges

[root](#folder-server) [configuration](#folder-server-configuration) [configs](#folder-server-configuration-configs)

## nginx.config.conf

- Subject: nginx
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 82

Blank lines 14

Bytes 2454

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1b161f4d8674d46522abdbe34c2b783bd74efab671e8393b631490f9d1b5caf4.generated.txt)

[root](#folder-server) [configuration](#folder-server-configuration) [configs](#folder-server-configuration-configs)

## site.config.conf

- Subject: site
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 336

Blank lines 60

Bytes 15491

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.547285f28d94380d5e3bb824070be0eea3126a790f1f5eddd769d540091f8ca0.generated.txt)

[root](#folder-server)

## runtime

A **container** holding **49** files, **872** lines of code, **813** definitions and **447** call edges.

### Stats

Files 49

Lines of code 872

Blank lines 114

Bytes 881607317

Definitions 813

Exported 0

Callable 319

Call edges 447

isolated flow 527

entry flow 117

leaf flow 94

relay flow 75

Findings no anomalies

### Folders

[backups](#folder-server-runtime-backups)

A **subject** holding **48** files, **0** lines of code, **596** definitions and **343** call edges.

[entrypoints](#folder-server-runtime-entrypoints)

A **concern** on the **runtime** layer holding **1** file, **872** lines of code, **217** definitions and **104** call edges.

[root](#folder-server) [runtime](#folder-server-runtime)

## backups

A **subject** holding **48** files, **0** lines of code, **596** definitions and **343** call edges.

### Stats

Files 48

Lines of code 0

Blank lines 0

Bytes 881573414

Definitions 596

Exported 0

Callable 235

Call edges 343

isolated flow 385

entry flow 86

leaf flow 69

relay flow 56

Findings no anomalies

the folder's walk 9612 steps

### Files

[banes-lab-2026-09-19-15-23-35.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-23-35-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-15-24-38.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-24-38-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-15-31-15.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-31-15-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-15-40-29.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-15-40-29-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-17-41-55.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-17-41-55-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-18-06-41.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-18-06-41-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-20-46-52.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-20-46-52-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-20-53-02.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-20-53-02-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-21-03-24.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-21-03-24-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-21-04-16.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-21-04-16-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-21-21-09.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-21-21-09-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-19-22-14-46.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-19-22-14-46-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-21-09-44-16.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-21-09-44-16-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-21-09-45-02.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-21-09-45-02-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-22-00-19-18.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-22-00-19-18-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-22-03-01-52.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-22-03-01-52-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-22-10-13-38.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-22-10-13-38-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-23-00-46-55.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-23-00-46-55-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-24-18-28-08.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-24-18-28-08-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-00-28-00.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-00-28-00-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-02-02-44.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-02-44-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-02-26-41.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-26-41-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-02-33-28.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-33-28-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-02-33-33.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-33-33-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-02-35-19.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-35-19-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-02-36-07.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-36-07-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-02-58-39.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-02-58-39-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-25-21-07-52.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-25-21-07-52-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-28-00-59-24.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-28-00-59-24-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-28-02-27-30.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-28-02-27-30-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-30-02-41-05.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-30-02-41-05-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-30-02-45-10.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-30-02-45-10-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-09-30-02-46-41.backup.conf](#file-server-runtime-backups-banes-lab-2026-09-30-02-46-41-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-10-03-00-57-03.backup.conf](#file-server-runtime-backups-banes-lab-2026-10-03-00-57-03-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-2026-10-05-10-13-39.backup.conf](#file-server-runtime-backups-banes-lab-2026-10-05-10-13-39-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-backup_2026-09-28-01-45-23.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-09-28-01-45-23-backup-tgz)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-backup_2026-09-30-03-03-14.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-09-30-03-03-14-backup-tgz)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-backup_2026-10-02-03-32-20.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-10-02-03-32-20-backup-tgz)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-backup_2026-10-03-00-43-33.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-10-03-00-43-33-backup-tgz)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[banes-lab-backup_2026-10-03-00-55-03.backup.tgz](#file-server-runtime-backups-banes-lab-backup-2026-10-03-00-55-03-backup-tgz)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[catalog-2026-09-30-02-45-10.backup.js](#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

- outside the naming grammar
- 0 lines of code
- 137 definitions
- 83 call edges

[catalog-2026-09-30-02-46-41.backup.js](#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

- outside the naming grammar
- 0 lines of code
- 137 definitions
- 83 call edges

[catalog-2026-10-03-00-57-03.backup.js](#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

- outside the naming grammar
- 0 lines of code
- 137 definitions
- 83 call edges

[catalog-2026-10-05-10-13-39.backup.js](#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

- outside the naming grammar
- 0 lines of code
- 185 definitions
- 94 call edges

[nginx-2026-09-30-02-45-10.backup.conf](#file-server-runtime-backups-nginx-2026-09-30-02-45-10-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[nginx-2026-09-30-02-46-41.backup.conf](#file-server-runtime-backups-nginx-2026-09-30-02-46-41-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[nginx-2026-10-03-00-57-03.backup.conf](#file-server-runtime-backups-nginx-2026-10-03-00-57-03-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[nginx-2026-10-05-10-13-39.backup.conf](#file-server-runtime-backups-nginx-2026-10-05-10-13-39-backup-conf)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-15-23-35.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 5646

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-15-24-38.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 6486

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-15-31-15.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 6492

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-15-40-29.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 6492

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-17-41-55.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 6817

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-18-06-41.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 7180

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-20-46-52.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 7275

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-20-53-02.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 7228

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-21-03-24.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 7000

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-21-04-16.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8203

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-21-21-09.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 8915

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-19-22-14-46.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 9087

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-21-09-44-16.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10133

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-21-09-45-02.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 10133

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-22-00-19-18.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 11124

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-22-03-01-52.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 11124

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-22-10-13-38.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12008

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-23-00-46-55.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12218

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-24-18-28-08.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12474

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-00-28-00.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 13895

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-02-02-44.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16349

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-02-26-41.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-02-33-28.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-02-33-33.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-02-35-19.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-02-36-07.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-02-58-39.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-25-21-07-52.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 16624

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-28-00-59-24.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 21247

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-28-02-27-30.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12596

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-30-02-41-05.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12723

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-30-02-45-10.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12723

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-09-30-02-46-41.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 12723

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-10-03-00-57-03.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 13641

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-2026-10-05-10-13-39.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 15491

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-backup_2026-09-28-01-45-23.backup.tgz

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 213564764

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-backup_2026-09-30-03-03-14.backup.tgz

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 150057974

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-backup_2026-10-02-03-32-20.backup.tgz

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 150528459

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-backup_2026-10-03-00-43-33.backup.tgz

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 150433573

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## banes-lab-backup_2026-10-03-00-55-03.backup.tgz

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 216485347

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## catalog-2026-09-30-02-45-10.backup.js

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18142

Definitions 137

Exported 0

Callable 52

Call edges 83

isolated flow 90

entry flow 19

leaf flow 15

relay flow 13

Findings no anomalies

isObject:22
**leaf** · `in 19` · `out 0`
calls: none
called by: [isEntryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isRecordLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isShardList](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

messageOf:407
**leaf** · `in 9` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

isText:25
**leaf** · `in 8` · `out 0`
calls: none
called by: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

read:67
**leaf** · `in 6` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

respond:372
**leaf** · `in 6` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

argOf:380
**leaf** · `in 5` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

refuse:377
**relay** · `in 4` · `out 2`
calls: [filled](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

localOf:87
**leaf** · `in 3` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

isMissing:74
**leaf** · `in 2` · `out 0`
calls: none
called by: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

rowsOf:90
**leaf** · `in 2` · `out 0`
calls: none
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

knownRows:283
**leaf** · `in 2` · `out 0`
calls: none
called by: [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

isIdRow:58
**relay** · `in 1` · `out 4`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

isMoveRow:61
**relay** · `in 1` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

movesOf:105
**relay** · `in 1` · `out 3`
calls: [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

isTitledRow:64
**relay** · `in 1` · `out 2`
calls: [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

readIfPresent:77
**relay** · `in 1` · `out 2`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [cached](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

isTable:28
**relay** · `in 1` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

matchedKeys:221
**relay** · `in 1` · `out 1`
calls: [oneEditApart](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [termScores](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

searchKind:246
**relay** · `in 1` · `out 1`
calls: [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

byWords:274
**relay** · `in 1` · `out 1`
calls: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

byName:289
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

byFacets:306
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

pageExists:471
**relay** · `in 1` · `out 1`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: [markdownCanonical](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

filled:153
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

normalizeWord:180
**leaf** · `in 1` · `out 0`
calls: none
called by: [wordsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

oneEditApart:207
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

byId:296
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

byWalk:330
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)

q:410
**entry** · `in 0` · `out 11`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

run:383
**entry** · `in 0` · `out 10`
calls: [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [byWalk](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

loadState:114
**entry** · `in 0` · `out 8`
calls: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

missing:453
**entry** · `in 0` · `out 5`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isQueryLeaf:31
**entry** · `in 0` · `out 4`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isSearchLeaf:37
**entry** · `in 0` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isResolveLeaf:40
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isSearchIndex:43
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isPostingShard:46
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isSlugShard:49
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

entriesOf:99
**entry** · `in 0` · `out 2`
calls: [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

staticQuery:467
**entry** · `in 0` · `out 2`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isShardList:34
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isEntryLeaf:52
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

isRecordLeaf:55
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

cached:146
**entry** · `in 0` · `out 1`
calls: [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

wordsOf:192
**entry** · `in 0` · `out 1`
calls: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

termScores:232
**entry** · `in 0` · `out 1`
calls: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

markdownCanonical:482
**entry** · `in 0` · `out 1`
calls: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-45-10-backup-js)
called by: none

EXTENSION:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_PATH:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_PATH:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_PATH:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_PATH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_PATH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUGS_PATH:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_PATH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_PATH:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATIONS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_EXTENSION:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_EXTENSION:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_TWIN:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_ROUTE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_PAGE:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

states:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moves:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moved:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stateOf:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mtime:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugOf:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joined:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelledOf:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapped:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelled:181
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:194
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:211
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixed:226
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scores:233
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:247
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perWord:253
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scoresAll:256
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:257
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:259
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:260
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rankOf:266
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leftAt:270
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rightAt:271
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:275
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:290
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shard:291
**isolated** · `in 0` · `out 0`
calls: none
called by: none

answer:292
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:293
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:297
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:298
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:307
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lists:308
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:319
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sets:323
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first = []]:324
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:331
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:332
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontier:333
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:334
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:335
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:338
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numberOf:365
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:369
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ limits }:384
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:386
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:399
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:402
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:411
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ args }:413
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:414
**isolated** · `in 0` · `out 0`
calls: none
called by: none

operations:415
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[operation]: 416

**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:425
**isolated** · `in 0` · `out 0`
calls: none
called by: none

limit:430
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:431
**isolated** · `in 0` · `out 0`
calls: none
called by: none

max:432
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:440
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:455
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:460
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:468
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:486
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:487
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:488
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 2173 steps

### Syntax kinds

identifier 1064

property_identifier 293

member_expression 267

arguments 242

call_expression 233

binary_expression 156

lexical_declaration 151

variable_declarator 151

### Once only

program 1

import_statement 1

import_clause 1

while_statement 1

assignment_pattern 1

for_statement 1

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## catalog-2026-09-30-02-46-41.backup.js

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 18142

Definitions 137

Exported 0

Callable 52

Call edges 83

isolated flow 90

entry flow 19

leaf flow 15

relay flow 13

Findings no anomalies

isObject:22
**leaf** · `in 19` · `out 0`
calls: none
called by: [isEntryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isRecordLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isShardList](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

messageOf:407
**leaf** · `in 9` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

isText:25
**leaf** · `in 8` · `out 0`
calls: none
called by: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

read:67
**leaf** · `in 6` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

respond:372
**leaf** · `in 6` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

argOf:380
**leaf** · `in 5` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

refuse:377
**relay** · `in 4` · `out 2`
calls: [filled](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

localOf:87
**leaf** · `in 3` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

isMissing:74
**leaf** · `in 2` · `out 0`
calls: none
called by: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

rowsOf:90
**leaf** · `in 2` · `out 0`
calls: none
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

knownRows:283
**leaf** · `in 2` · `out 0`
calls: none
called by: [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

isIdRow:58
**relay** · `in 1` · `out 4`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

isMoveRow:61
**relay** · `in 1` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

movesOf:105
**relay** · `in 1` · `out 3`
calls: [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

isTitledRow:64
**relay** · `in 1` · `out 2`
calls: [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

readIfPresent:77
**relay** · `in 1` · `out 2`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [cached](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

isTable:28
**relay** · `in 1` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

matchedKeys:221
**relay** · `in 1` · `out 1`
calls: [oneEditApart](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [termScores](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

searchKind:246
**relay** · `in 1` · `out 1`
calls: [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

byWords:274
**relay** · `in 1` · `out 1`
calls: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

byName:289
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

byFacets:306
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

pageExists:471
**relay** · `in 1` · `out 1`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: [markdownCanonical](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

filled:153
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

normalizeWord:180
**leaf** · `in 1` · `out 0`
calls: none
called by: [wordsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

oneEditApart:207
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

byId:296
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

byWalk:330
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)

q:410
**entry** · `in 0` · `out 11`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

run:383
**entry** · `in 0` · `out 10`
calls: [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [byWalk](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

loadState:114
**entry** · `in 0` · `out 8`
calls: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

missing:453
**entry** · `in 0` · `out 5`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isQueryLeaf:31
**entry** · `in 0` · `out 4`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isSearchLeaf:37
**entry** · `in 0` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isResolveLeaf:40
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isSearchIndex:43
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isPostingShard:46
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isSlugShard:49
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

entriesOf:99
**entry** · `in 0` · `out 2`
calls: [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

staticQuery:467
**entry** · `in 0` · `out 2`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isShardList:34
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isEntryLeaf:52
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

isRecordLeaf:55
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

cached:146
**entry** · `in 0` · `out 1`
calls: [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

wordsOf:192
**entry** · `in 0` · `out 1`
calls: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

termScores:232
**entry** · `in 0` · `out 1`
calls: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

markdownCanonical:482
**entry** · `in 0` · `out 1`
calls: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-09-30-02-46-41-backup-js)
called by: none

EXTENSION:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_PATH:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_PATH:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_PATH:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_PATH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_PATH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUGS_PATH:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_PATH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_PATH:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATIONS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_EXTENSION:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_EXTENSION:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_TWIN:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_ROUTE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_PAGE:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

states:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moves:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moved:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stateOf:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mtime:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugOf:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joined:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelledOf:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapped:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelled:181
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:194
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:211
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixed:226
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scores:233
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:247
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perWord:253
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scoresAll:256
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:257
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:259
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:260
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rankOf:266
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leftAt:270
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rightAt:271
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:275
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:290
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shard:291
**isolated** · `in 0` · `out 0`
calls: none
called by: none

answer:292
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:293
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:297
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:298
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:307
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lists:308
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:319
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sets:323
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first = []]:324
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:331
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:332
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontier:333
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:334
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:335
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:338
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numberOf:365
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:369
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ limits }:384
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:386
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:399
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:402
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:411
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ args }:413
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:414
**isolated** · `in 0` · `out 0`
calls: none
called by: none

operations:415
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[operation]: 416

**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:425
**isolated** · `in 0` · `out 0`
calls: none
called by: none

limit:430
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:431
**isolated** · `in 0` · `out 0`
calls: none
called by: none

max:432
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:440
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:455
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:460
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:468
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:486
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:487
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:488
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 2173 steps

### Syntax kinds

identifier 1064

property_identifier 293

member_expression 267

arguments 242

call_expression 233

binary_expression 156

lexical_declaration 151

variable_declarator 151

### Once only

program 1

import_statement 1

import_clause 1

while_statement 1

assignment_pattern 1

for_statement 1

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## catalog-2026-10-03-00-57-03.backup.js

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 17918

Definitions 137

Exported 0

Callable 52

Call edges 83

isolated flow 90

entry flow 19

leaf flow 15

relay flow 13

Findings no anomalies

isObject:22
**leaf** · `in 19` · `out 0`
calls: none
called by: [isEntryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isRecordLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isShardList](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

messageOf:395
**leaf** · `in 9` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

isText:25
**leaf** · `in 8` · `out 0`
calls: none
called by: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

read:67
**leaf** · `in 6` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

respond:360
**leaf** · `in 6` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

argOf:368
**leaf** · `in 5` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

refuse:365
**relay** · `in 4` · `out 2`
calls: [filled](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

localOf:88
**leaf** · `in 3` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

isMissing:74
**leaf** · `in 2` · `out 0`
calls: none
called by: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

rowsOf:91
**leaf** · `in 2` · `out 0`
calls: none
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

knownRows:282
**leaf** · `in 2` · `out 0`
calls: none
called by: [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

isIdRow:58
**relay** · `in 1` · `out 4`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

isMoveRow:61
**relay** · `in 1` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

movesOf:106
**relay** · `in 1` · `out 3`
calls: [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

isTitledRow:64
**relay** · `in 1` · `out 2`
calls: [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

readIfPresent:77
**relay** · `in 1` · `out 2`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [cached](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

isTable:28
**relay** · `in 1` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

matchedKeys:220
**relay** · `in 1` · `out 1`
calls: [oneEditApart](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [termScores](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

searchKind:245
**relay** · `in 1` · `out 1`
calls: [isTitledRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

byWords:273
**relay** · `in 1` · `out 1`
calls: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

byName:288
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

byFacets:305
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

pageExists:455
**relay** · `in 1` · `out 1`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: [markdownCanonical](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

filled:154
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

normalizeWord:181
**leaf** · `in 1` · `out 0`
calls: none
called by: [wordsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

oneEditApart:208
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

byId:295
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

byWalk:318
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)

q:398
**entry** · `in 0` · `out 11`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

run:371
**entry** · `in 0` · `out 10`
calls: [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [byWalk](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

loadState:115
**entry** · `in 0` · `out 8`
calls: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

missing:441
**entry** · `in 0` · `out 5`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isQueryLeaf:31
**entry** · `in 0` · `out 4`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isSearchLeaf:37
**entry** · `in 0` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isResolveLeaf:40
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isSearchIndex:43
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isPostingShard:46
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isSlugShard:49
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

entriesOf:100
**entry** · `in 0` · `out 2`
calls: [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

staticQuery:451
**entry** · `in 0` · `out 2`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isShardList:34
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isEntryLeaf:52
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

isRecordLeaf:55
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

cached:147
**entry** · `in 0` · `out 1`
calls: [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

wordsOf:193
**entry** · `in 0` · `out 1`
calls: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

termScores:231
**entry** · `in 0` · `out 1`
calls: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

markdownCanonical:467
**entry** · `in 0` · `out 1`
calls: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-03-00-57-03-backup-js)
called by: none

EXTENSION:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_PATH:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_PATH:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_PATH:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_PATH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_PATH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUGS_PATH:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_PATH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_PATH:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATIONS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_EXTENSION:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_EXTENSION:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_TWIN:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_ROUTE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_PAGE:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

states:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moves:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moved:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stateOf:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mtime:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugOf:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joined:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelledOf:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapped:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelled:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:183
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:195
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:212
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixed:225
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scores:232
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:246
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perWord:252
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scoresAll:255
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:256
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:258
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:259
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rankOf:265
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leftAt:269
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rightAt:270
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:274
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:289
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shard:290
**isolated** · `in 0` · `out 0`
calls: none
called by: none

answer:291
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:292
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:296
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:297
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:306
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lists:307
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:310
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sets:314
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first = []]:315
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:319
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:320
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontier:321
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:322
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:323
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:326
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numberOf:353
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:357
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ limits }:372
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:374
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:387
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:390
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:399
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ args }:401
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:402
**isolated** · `in 0` · `out 0`
calls: none
called by: none

operations:403
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[operation]: 404

**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:413
**isolated** · `in 0` · `out 0`
calls: none
called by: none

limit:418
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:419
**isolated** · `in 0` · `out 0`
calls: none
called by: none

max:420
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:428
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:443
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:448
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:452
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:471
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:472
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:473
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 2173 steps

### Syntax kinds

identifier 1064

property_identifier 293

member_expression 267

arguments 242

call_expression 233

binary_expression 156

lexical_declaration 151

variable_declarator 151

### Once only

program 1

import_statement 1

import_clause 1

while_statement 1

assignment_pattern 1

for_statement 1

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## catalog-2026-10-05-10-13-39.backup.js

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 25488

Definitions 185

Exported 0

Callable 79

Call edges 94

isolated flow 115

entry flow 29

leaf flow 24

relay flow 17

Findings no anomalies

isObject:32
**leaf** · `in 18` · `out 0`
calls: none
called by: [hasObjects](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isEntryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isIdsHead](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isRecordLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

argOf:505
**leaf** · `in 7` · `out 0`
calls: none
called by: [emptyValue](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

respond:489
**leaf** · `in 6` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

messageOf:494
**leaf** · `in 5` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

isText:35
**leaf** · `in 4` · `out 0`
calls: none
called by: [hasRef](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [hasTexts](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

read:86
**leaf** · `in 4` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

localOf:107
**leaf** · `in 3` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

knownRows:174
**leaf** · `in 3` · `out 0`
calls: none
called by: [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

slugsOf:376
**leaf** · `in 3` · `out 0`
calls: none
called by: [nameMatches](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [nearKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

groupRows:148
**relay** · `in 2` · `out 4`
calls: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [allRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [rowOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

normalizeWord:243
**relay** · `in 2` · `out 2`
calls: [singularOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [spelledOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [nameKeyOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [wordsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

hasTexts:41
**relay** · `in 2` · `out 1`
calls: [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

isMissing:93
**leaf** · `in 2` · `out 0`
calls: none
called by: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

rowsOf:110
**leaf** · `in 2` · `out 0`
calls: none
called by: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

slugOf:203
**leaf** · `in 2` · `out 0`
calls: none
called by: [nameKeyOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [nameMatches](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

textOrder:327
**leaf** · `in 2` · `out 0`
calls: none
called by: [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [rankOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

sharedPrefix:419
**leaf** · `in 2` · `out 0`
calls: none
called by: [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

numberOf:482
**leaf** · `in 2` · `out 0`
calls: none
called by: [badOffset](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

isMoveRow:80
**relay** · `in 1` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

refuse:497
**relay** · `in 1` · `out 3`
calls: [filled](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

isIdRow:77
**relay** · `in 1` · `out 2`
calls: [hasTexts](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

readIfPresent:96
**relay** · `in 1` · `out 2`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [cached](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

byId:432
**relay** · `in 1` · `out 2`
calls: [allRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

isTable:38
**relay** · `in 1` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

hasObjects:44
**relay** · `in 1` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

allRows:170
**relay** · `in 1` · `out 1`
calls: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

oneEditApart:268
**relay** · `in 1` · `out 1`
calls: [isSwap](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

matchedKeys:281
**relay** · `in 1` · `out 1`
calls: [oneEditApart](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [termScores](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

byWords:345
**relay** · `in 1` · `out 1`
calls: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

fuzzyKeys:389
**relay** · `in 1` · `out 1`
calls: [stemOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [nameMatches](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

byFacets:439
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

pageExists:652
**relay** · `in 1` · `out 1`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: [markdownCanonical](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

filled:200
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

spelledOf:219
**leaf** · `in 1` · `out 0`
calls: none
called by: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

singularOf:232
**leaf** · `in 1` · `out 0`
calls: none
called by: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

isSwap:262
**leaf** · `in 1` · `out 0`
calls: none
called by: [oneEditApart](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

searchKind:306
**leaf** · `in 1` · `out 0`
calls: none
called by: [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

caseSplit:356
**leaf** · `in 1` · `out 0`
calls: none
called by: [nameKeyOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

stemOf:384
**leaf** · `in 1` · `out 0`
calls: none
called by: [fuzzyKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

byName:412
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

byWalk:452
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)

run:569
**entry** · `in 0` · `out 13`
calls: [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [byWalk](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [numberOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

nameSuggestions:426
**entry** · `in 0` · `out 4`
calls: [sharedPrefix](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [sharedPrefix](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [textOrder](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

q:590
**entry** · `in 0` · `out 4`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

missing:632
**entry** · `in 0` · `out 4`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isQueryLeaf:47
**entry** · `in 0` · `out 3`
calls: [hasObjects](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [hasTexts](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isSearchLeaf:56
**entry** · `in 0` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

nameKeyOf:369
**entry** · `in 0` · `out 3`
calls: [caseSplit](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [slugOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

nameMatches:400
**entry** · `in 0` · `out 3`
calls: [fuzzyKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [slugOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

movesOf:622
**entry** · `in 0` · `out 3`
calls: [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isResolveLeaf:59
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isSearchIndex:62
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isPostingShard:65
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isSlugShard:68
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

entriesOf:194
**entry** · `in 0` · `out 2`
calls: [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

staticQuery:648
**entry** · `in 0` · `out 2`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isIdsHead:53
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isEntryLeaf:71
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

isRecordLeaf:74
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

hasRef:83
**entry** · `in 0` · `out 1`
calls: [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

loadState:119
**entry** · `in 0` · `out 1`
calls: [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

cached:141
**entry** · `in 0` · `out 1`
calls: [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

rowOf:166
**entry** · `in 0` · `out 1`
calls: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

wordsOf:247
**entry** · `in 0` · `out 1`
calls: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

termScores:292
**entry** · `in 0` · `out 1`
calls: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

rankOf:337
**entry** · `in 0` · `out 1`
calls: [textOrder](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

nearKeys:380
**entry** · `in 0` · `out 1`
calls: [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

emptyValue:516
**entry** · `in 0` · `out 1`
calls: [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

badOffset:524
**entry** · `in 0` · `out 1`
calls: [numberOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

markdownCanonical:664
**entry** · `in 0` · `out 1`
calls: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-backups-catalog-2026-10-05-10-13-39-backup-js)
called by: none

EXTENSION:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_PATH:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_PATH:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_PATH:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_PATH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_PATH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUGS_PATH:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_PATH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_PATH:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_SEPARATOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATIONS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGING:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATION_OPTIONS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_OPTION:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGIT_CHARACTERS:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PERMANENT_REDIRECT:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_EXTENSION:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_EXTENSION:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_TWIN:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_ROUTE:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_PAGE:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

states:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stateOf:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mtime:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

searchLeafOf:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugRulesOf:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joined:205
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffixes:223
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:233
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:240
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelled:244
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:249
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:285
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixed:286
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scores:293
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:307
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perWord:313
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:316
**isolated** · `in 0` · `out 0`
calls: none
called by: none

score:321
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:322
**isolated** · `in 0` · `out 0`
calls: none
called by: none

length:328
**isolated** · `in 0` · `out 0`
calls: none
called by: none

difference:330
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leftAt:341
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rightAt:342
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:347
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:357
**isolated** · `in 0` · `out 0`
calls: none
called by: none

previousLower:358
**isolated** · `in 0` · `out 0`
calls: none
called by: none

upper:360
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shard:377
**isolated** · `in 0` · `out 0`
calls: none
called by: none

letters:381
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fitting:385
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[suffix]: 386

**isolated** · `in 0` · `out 0`
calls: none
called by: none

near:390
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edits:391
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:395
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugRules:401
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wordRules:402
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:413
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:420
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:427
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:433
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:440
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lists:441
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:444
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sets:448
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first = []]:449
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:453
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:454
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontier:455
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hop:456
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:457
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:459
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:460
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:466
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:486
**isolated** · `in 0` · `out 0`
calls: none
called by: none

values:498
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownParameter:508
**isolated** · `in 0` · `out 0`
calls: none
called by: none

options:512
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:513
**isolated** · `in 0` · `out 0`
calls: none
called by: none

badLimit:517
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ limits }:518
**isolated** · `in 0` · `out 0`
calls: none
called by: none

badDepth:527
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:528
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inRange:529
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownRelation:532
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ relation }:533
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownKind:538
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHECKS:544
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refusalOf:553
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:585
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ args }:592
**isolated** · `in 0` · `out 0`
calls: none
called by: none

operations:593
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refusal:594
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[operation]: 595

**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:600
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:601
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suggestions:603
**isolated** · `in 0` · `out 0`
calls: none
called by: none

limit:612
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:613
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moved:624
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:634
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moves:635
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:640
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:649
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:668
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:669
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:670
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 3093 steps

### Syntax kinds

identifier 1487

property_identifier 450

member_expression 385

arguments 339

call_expression 322

binary_expression 232

lexical_declaration 213

variable_declarator 213

### Once only

program 1

import_statement 1

import_clause 1

assignment_pattern 1

escape_sequence 1

export_statement 1

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## nginx-2026-09-30-02-45-10.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 2454

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## nginx-2026-09-30-02-46-41.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 2454

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## nginx-2026-10-03-00-57-03.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 2454

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime) [backups](#folder-server-runtime-backups)

## nginx-2026-10-05-10-13-39.backup.conf

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 2454

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-server) [runtime](#folder-server-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **1** file, **872** lines of code, **217** definitions and **104** call edges.

### Stats

Files 1

Lines of code 872

Blank lines 114

Bytes 33903

Definitions 217

Exported 0

Callable 84

Call edges 104

isolated flow 142

entry flow 31

leaf flow 25

relay flow 19

Findings no anomalies

the folder's walk 3864 steps

### Files

[catalog.entrypoint.ts](#file-server-runtime-entrypoints-catalog-entrypoint-ts)

- Subject: catalog
- Concern: entrypoint
- Layer: runtime
- 872 lines of code
- 217 definitions
- 104 call edges

[root](#folder-server) [runtime](#folder-server-runtime) [entrypoints](#folder-server-runtime-entrypoints)

## catalog.entrypoint.ts

- Subject: catalog
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 872

Blank lines 114

Bytes 33903

Definitions 217

Exported 0

Callable 84

Call edges 104

isolated flow 142

entry flow 31

leaf flow 25

relay flow 19

Findings no anomalies

isObject:174
**leaf** · `in 19` · `out 0`
calls: none
called by: [hasObjects](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isEntryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isIdsHead](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isPostingShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isRecordLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isResolveLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isSearchLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isSlugShard](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

argOf:791
**leaf** · `in 7` · `out 0`
calls: none
called by: [emptyValue](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

respond:772
**leaf** · `in 6` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

read:247
**leaf** · `in 5` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [indexRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [loadState](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

messageOf:778
**leaf** · `in 5` · `out 0`
calls: none
called by: [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [missing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [staticQuery](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

isText:178
**leaf** · `in 4` · `out 0`
calls: none
called by: [hasRef](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [hasTexts](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

localOf:270
**leaf** · `in 4` · `out 0`
calls: none
called by: [entriesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [indexRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

rowsOf:274
**leaf** · `in 4` · `out 0`
calls: none
called by: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [indexRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [indexRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

slugsOf:626
**relay** · `in 3` · `out 2`
calls: [resolveLeafOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [shardsUnder](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [nameMatches](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [nearKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

knownRows:345
**leaf** · `in 3` · `out 0`
calls: none
called by: [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

groupRows:316
**relay** · `in 2` · `out 4`
calls: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [allRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [rowOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

normalizeWord:463
**relay** · `in 2` · `out 2`
calls: [singularOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [spelledOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [nameKeyOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [wordsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

hasTexts:186
**relay** · `in 2` · `out 1`
calls: [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [isIdRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

isMissing:255
**leaf** · `in 2` · `out 0`
calls: none
called by: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

resolveLeafOf:360
**leaf** · `in 2` · `out 0`
calls: none
called by: [slugRulesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

shardsUnder:372
**leaf** · `in 2` · `out 0`
calls: none
called by: [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [termScores](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

slugOf:399
**leaf** · `in 2` · `out 0`
calls: none
called by: [nameKeyOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [nameMatches](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

textOrder:572
**leaf** · `in 2` · `out 0`
calls: none
called by: [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [rankOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

sharedPrefix:686
**leaf** · `in 2` · `out 0`
calls: none
called by: [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [nameSuggestions](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

numberOf:764
**leaf** · `in 2` · `out 0`
calls: none
called by: [badOffset](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

isMoveRow:239
**relay** · `in 1` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [movesOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

refuse:782
**relay** · `in 1` · `out 3`
calls: [filled](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [q](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

isIdRow:235
**relay** · `in 1` · `out 2`
calls: [hasTexts](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

readIfPresent:259
**relay** · `in 1` · `out 2`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [cached](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

byId:701
**relay** · `in 1` · `out 2`
calls: [allRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

isTable:182
**relay** · `in 1` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [isSearchIndex](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

hasObjects:190
**relay** · `in 1` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [isQueryLeaf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

allRows:340
**relay** · `in 1` · `out 1`
calls: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

spelledOf:436
**relay** · `in 1` · `out 1`
calls: [isPrefixedStem](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

oneEditApart:493
**relay** · `in 1` · `out 1`
calls: [isSwap](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

matchedKeys:509
**relay** · `in 1` · `out 1`
calls: [oneEditApart](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [termScores](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

byWords:592
**relay** · `in 1` · `out 1`
calls: [searchKind](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

fuzzyKeys:651
**relay** · `in 1` · `out 1`
calls: [stemOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [nameMatches](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

byFacets:709
**relay** · `in 1` · `out 1`
calls: [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

pageExists:961
**relay** · `in 1` · `out 1`
calls: [isMissing](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: [markdownCanonical](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

filled:395
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

isPrefixedStem:416
**leaf** · `in 1` · `out 0`
calls: none
called by: [spelledOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

singularOf:451
**leaf** · `in 1` · `out 0`
calls: none
called by: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

isSwap:484
**leaf** · `in 1` · `out 0`
calls: none
called by: [oneEditApart](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

searchKind:545
**leaf** · `in 1` · `out 0`
calls: none
called by: [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

caseSplit:604
**leaf** · `in 1` · `out 0`
calls: none
called by: [nameKeyOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

stemOf:643
**leaf** · `in 1` · `out 0`
calls: none
called by: [fuzzyKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

byName:676
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

byWalk:733
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)

run:873
**entry** · `in 0` · `out 13`
calls: [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [byFacets](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [byId](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [byName](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [byWalk](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [byWords](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [knownRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [numberOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

indexRows:381
**entry** · `in 0` · `out 4`
calls: [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

nameSuggestions:694
**entry** · `in 0` · `out 4`
calls: [sharedPrefix](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [sharedPrefix](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [textOrder](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

q:895
**entry** · `in 0` · `out 4`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [refuse](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

missing:939
**entry** · `in 0` · `out 4`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isQueryLeaf:194
**entry** · `in 0` · `out 3`
calls: [hasObjects](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [hasTexts](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isSearchLeaf:207
**entry** · `in 0` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isResolveLeaf:211
**entry** · `in 0` · `out 3`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

nameKeyOf:618
**entry** · `in 0` · `out 3`
calls: [caseSplit](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [slugOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

nameMatches:663
**entry** · `in 0` · `out 3`
calls: [fuzzyKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [slugOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

movesOf:928
**entry** · `in 0` · `out 3`
calls: [isMoveRow](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [rowsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isSearchIndex:215
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isTable](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isPostingShard:219
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isSlugShard:223
**entry** · `in 0` · `out 2`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

entriesOf:388
**entry** · `in 0` · `out 2`
calls: [localOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

termScores:525
**entry** · `in 0` · `out 2`
calls: [matchedKeys](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [shardsUnder](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

staticQuery:956
**entry** · `in 0` · `out 2`
calls: [messageOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts), [respond](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isIdsHead:203
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isEntryLeaf:227
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

isRecordLeaf:231
**entry** · `in 0` · `out 1`
calls: [isObject](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

hasRef:243
**entry** · `in 0` · `out 1`
calls: [isText](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

loadState:284
**entry** · `in 0` · `out 1`
calls: [read](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

cached:308
**entry** · `in 0` · `out 1`
calls: [readIfPresent](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

rowOf:335
**entry** · `in 0` · `out 1`
calls: [groupRows](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

slugRulesOf:368
**entry** · `in 0` · `out 1`
calls: [resolveLeafOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

wordsOf:468
**entry** · `in 0` · `out 1`
calls: [normalizeWord](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

rankOf:583
**entry** · `in 0` · `out 1`
calls: [textOrder](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

nearKeys:638
**entry** · `in 0` · `out 1`
calls: [slugsOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

emptyValue:806
**entry** · `in 0` · `out 1`
calls: [argOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

badOffset:817
**entry** · `in 0` · `out 1`
calls: [numberOf](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

markdownCanonical:973
**entry** · `in 0` · `out 1`
calls: [pageExists](33-Anatomy.Bane's-Lab-Server#file-server-runtime-entrypoints-catalog-entrypoint-ts)
called by: none

NjsRequest:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Row:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Table:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IdRow:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MoveRow:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Address:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IdsShard:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IdsHead:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FuzzyRules:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NameMatch:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QueryLeaf:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlugRules:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WordRules:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SearchLeaf:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShardMap:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SearchIndex:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolveLeaf:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PostingShard:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlugShard:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EntryLeaf:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RecordLeaf:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

State:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Ranked:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Refusal:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_PATH:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_PATH:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_PATH:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_PATH:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_PATH:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_PATH:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_PATH:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_SEPARATOR:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATIONS:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGING:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATION_OPTIONS:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_OPTION:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGIT_CHARACTERS:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PERMANENT_REDIRECT:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_EXTENSION:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_EXTENSION:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_TWIN:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_ROUTE:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_PAGE:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Guard:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

states:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:276
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:285
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stateOf:297
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mtime:299
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:303
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:317
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:341
**isolated** · `in 0` · `out 0`
calls: none
called by: none

searchLeafOf:352
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joined:401
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listedOf:425
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffixes:441
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:452
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:459
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spelled:464
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:470
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:517
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixed:518
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scores:531
**isolated** · `in 0` · `out 0`
calls: none
called by: none

postings:532
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:551
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perWord:557
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:560
**isolated** · `in 0` · `out 0`
calls: none
called by: none

score:565
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:566
**isolated** · `in 0` · `out 0`
calls: none
called by: none

length:573
**isolated** · `in 0` · `out 0`
calls: none
called by: none

difference:575
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leftAt:587
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rightAt:588
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:594
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:605
**isolated** · `in 0` · `out 0`
calls: none
called by: none

previousLower:606
**isolated** · `in 0` · `out 0`
calls: none
called by: none

upper:608
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugs:630
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shard:632
**isolated** · `in 0` · `out 0`
calls: none
called by: none

letters:639
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fitting:644
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[suffix]: 647

**isolated** · `in 0` · `out 0`
calls: none
called by: none

near:652
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edits:653
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:657
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugRules:664
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wordRules:665
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:677
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:687
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:695
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:702
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:714
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lists:715
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:721
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sets:725
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first = []]:726
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:734
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:735
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontier:736
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hop:737
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:738
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:740
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:741
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:747
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:768
**isolated** · `in 0` · `out 0`
calls: none
called by: none

values:783
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Check:795
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownParameter:797
**isolated** · `in 0` · `out 0`
calls: none
called by: none

options:801
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:802
**isolated** · `in 0` · `out 0`
calls: none
called by: none

badLimit:809
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ limits }:810
**isolated** · `in 0` · `out 0`
calls: none
called by: none

badDepth:822
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:823
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inRange:824
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownRelation:828
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ relation }:829
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownKind:835
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHECKS:842
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refusalOf:852
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:889
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ args }:897
**isolated** · `in 0` · `out 0`
calls: none
called by: none

operations:898
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refusal:899
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[operation]: 900

**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:905
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:906
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suggestions:908
**isolated** · `in 0` · `out 0`
calls: none
called by: none

limit:917
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:918
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moved:930
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:941
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moves:942
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:947
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:957
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:977
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:978
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:979
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 3864 steps

### Syntax kinds

identifier 1599

property_identifier 559

member_expression 416

arguments 370

call_expression 353

type_annotation 313

binary_expression 241

required_parameter 238

### Once only

program 1

import_statement 1

import_clause 1

intersection_type 1

assignment_pattern 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ce829a7c4fb127189c8a3d73adf6a8f42307909d920ec16b8aa291f2c3a3de3.generated.txt)

---

[Bane's Lab Deploy](32-Anatomy.Bane's-Lab-Deploy) · [Bane's Lab Social Share](34-Anatomy.Bane's-Lab-Social-Share)

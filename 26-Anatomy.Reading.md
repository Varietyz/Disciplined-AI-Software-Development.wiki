# Anatomy — Bane's Lab

> The Anatomy: the client source of this site, parsed on every build and published as the tree it is on disk, every folder and file with its stats, its syntax walk, its definitions and their call edges, and the diagnoses the parser ran.

Canonical: https://banes-lab.com/anatomy

# The Anatomy

The anatomy page shows the client source of this site, parsed on every build. The reading tab explains what the page measures, and the tree tab holds the source as it sits on disk, with every folder and file and, for each file, its syntax walk, its definitions with their call edges, and the source itself.

# Reading

## This page is derived

This section covers what the rest of the page is made of. This tab is the one part of the page I wrote, and everything else, every panel, every number and the whole tree tab, comes out of the build, which parsed every source file of the site's client, built the call graph, ran the diagnoses and laid every syntax node on a grid. The page renders that output by shape, as described in [derived state](12-Methodology.Verify#derived-state) on the methodology page. The module's totals are shown in the measurements, and the edges between its containers in [A1·b the import graph](#this-page-is-derived-panel-b).

### What the reader is seeing

A page that describes a codebase is prose about the codebase, and prose has no mechanism that makes it wrong when the codebase changes. An architecture page names three containers and the tree holds four, the fourth added the week after the page was written, and every reader of the page reasons about a tree that no longer exists. A description written by hand is a second copy of the tree, and a second copy disagrees with the first from the day one of them moves.

For this reason a page about a system is derived from the system in the same build that renders it, since otherwise it is only a claim. The derivation is published rather than a description of it, so the page can only be as wrong as the build that produced it. In practice, every number on this page is a measurement taken at build time. The tree tab shows the source as it sits on disk, and each file there shows its walk, its definitions and its source. Where a number here disagrees with the tree on disk, the tree is right and this page is stale.

To check this, pick any file on the tree tab and open the same file on disk. The definitions, the line count and the imports on the page match the file, or the page was not derived from it. The page describes the client source the reader is looking at and nothing behind it. The tooling that produced it, the documents that govern it and the checks that gate it are not on this tree, so they are not on this page.

The measurements are the same ones the quality tooling reads, namely how many definitions the parser found, how many call edges it resolved between them, how many calls it could not resolve, and the diagnoses it ran. A call the parser cannot resolve is counted and never guessed, so the resolution rate is a measured fraction and not a hope.

The import graph folds every import a file makes to the container that owns the imported file, so an edge is a container reaching into another container, counted. Which way those edges may run is described in [the direction axis](15-Architecture.Model#the-direction-axis) on the architecture page, and this graph shows which way they do run.

A1·a the measurements

Files 446

Lines of code 29944

Definitions 4376

Exported 2539

Callable 954

Call edges 1321

Unresolved calls 78

Resolution rate 0.94

Highest in-degree 197

Highest out-degree 18

isolated flow 3572

relay flow 311

entry flow 252

leaf flow 241

Findings no anomalies

A1·b the import graph

```mermaid
flowchart LR
n_assets["assets"]
n_configuration["configuration"]
n_core["core"]
n_domain["domain"]
n_presentation["presentation"]
n_runtime["runtime"]
n_types["types"]
n_configuration -- 28 imports --> n_assets
n_configuration -- 148 imports --> n_core
n_configuration -- 28 imports --> n_domain
n_configuration -- 104 imports --> n_types
n_core -- 5 imports --> n_assets
n_core -- 38 imports --> n_configuration
n_core -- 46 imports --> n_types
n_domain -- 12 imports --> n_assets
n_domain -- 75 imports --> n_configuration
n_domain -- 40 imports --> n_core
n_domain -- 69 imports --> n_types
n_presentation -- 37 imports --> n_assets
n_presentation -- 219 imports --> n_configuration
n_presentation -- 151 imports --> n_core
n_presentation -- 32 imports --> n_domain
n_presentation -- 112 imports --> n_types
n_runtime -- 1 import --> n_assets
n_runtime -- 7 imports --> n_core
n_runtime -- 1 import --> n_domain
n_runtime -- 7 imports --> n_presentation
n_runtime -- 2 imports --> n_types
```

## The four parts, measured

The four parts named in [a system is a graph](15-Architecture.Model#a-system-is-a-graph) on the architecture page are each measured here. The components are the definitions, the relations are the call edges between them, the schema is the set of diagnoses the parser can run, and the propagation is the fan-in every definition carries. The shape of the whole is shown in [B1·a structure](#the-four-parts-measured-panel-a), and the order in which it runs in [B1·b logical flow](#the-four-parts-measured-panel-b).

### Components, relations, schema, propagation

Every definition carries an in-degree and an out-degree, and the two decide its flow class. An entry has callees and no callers, a leaf has callers and no callees, a relay has both, and an isolated definition has neither. The flow classes are counted per file, per folder and for the whole tree, so a container that is mostly leaves and a container that is mostly relays read differently before a single file is opened.

The split between the two charts is the one described in [definitions own what, code owns how](15-Architecture.Model#definitions-own-what). The structure is what exists and how it is arranged, and the logical flow is what calls what when it runs. Both are read from the same syntax trees, so they cannot disagree with each other, only with a tree that has moved since the build.

B1·a structure

```mermaid
flowchart LR
n_root["root · 446 files"]
n_configuration["configuration · 160 files"]
n_core["core · 90 files"]
n_domain["domain · 31 files"]
n_presentation["presentation · 126 files"]
n_runtime["runtime · 2 files"]
n_types["types · 30 files"]
n_root --> n_configuration
n_root --> n_core
n_root --> n_domain
n_root --> n_presentation
n_root --> n_runtime
n_root --> n_types
n_configuration_constants["constants · 32 files · infrastructure"]
n_configuration_icons["icons · 28 files · infrastructure"]
n_configuration_strings["strings · 100 files · product"]
n_configuration --> n_configuration_constants
n_configuration --> n_configuration_icons
n_configuration --> n_configuration_strings
n_core_analyzers["analyzers · 4 files · processing"]
n_core_assets["assets · 27 files · infrastructure"]
n_core_buses["buses · 1 file · infrastructure"]
n_core_converters["converters · 5 files · processing"]
n_core_factories["factories · 1 file · infrastructure"]
n_core_ids["ids · 33 files · infrastructure"]
n_core_loaders["loaders · 4 files · infrastructure"]
n_core_matchers["matchers · 2 files · processing"]
n_core_normalizers["normalizers · 2 files · processing"]
n_core_observers["observers · 5 files · application"]
n_core_predicates["predicates · 3 files · infrastructure"]
n_core_registries["registries · 1 file · infrastructure"]
n_core_reporters["reporters · 1 file · operations"]
n_core_stores["stores · 1 file · application"]
n_core --> n_core_analyzers
n_core --> n_core_assets
n_core --> n_core_buses
n_core --> n_core_converters
n_core --> n_core_factories
n_core --> n_core_ids
n_core --> n_core_loaders
n_core --> n_core_matchers
n_core --> n_core_normalizers
n_core --> n_core_observers
n_core --> n_core_predicates
n_core --> n_core_registries
n_core --> n_core_reporters
n_core --> n_core_stores
n_domain_converters["converters · 25 files · processing"]
n_domain_loaders["loaders · 4 files · infrastructure"]
n_domain_registries["registries · 2 files · infrastructure"]
n_domain --> n_domain_converters
n_domain --> n_domain_loaders
n_domain --> n_domain_registries
n_presentation_components["components · 19 files · product"]
n_presentation_effects["effects · 4 files · product"]
n_presentation_records["records · 13 files · domain"]
n_presentation_renderers["renderers · 32 files · product"]
n_presentation_styles["styles · 31 files · product"]
n_presentation_tokens["tokens · 8 files · product"]
n_presentation_views["views · 12 files · product"]
n_presentation_widgets["widgets · 7 files · product"]
n_presentation --> n_presentation_components
n_presentation --> n_presentation_effects
n_presentation --> n_presentation_records
n_presentation --> n_presentation_renderers
n_presentation --> n_presentation_styles
n_presentation --> n_presentation_tokens
n_presentation --> n_presentation_views
n_presentation --> n_presentation_widgets
n_runtime_coordinators["coordinators · 1 file · application"]
n_runtime_entrypoints["entrypoints · 1 file · runtime"]
n_runtime --> n_runtime_coordinators
n_runtime --> n_runtime_entrypoints
```

B1·b logical flow

```mermaid
---
config:
layout: elk
---
flowchart TD
accTitle: anatomy flow: anatomy
accDescr: entry to exit call flow with branches, hooks, and teardown
anchor_3f2242[["anchor"]]
anchorOf_2186a8["anchorOf"]
appendChildren_7f34c9["appendChildren"]
applyAttributes_7c55d7["applyAttributes"]
attachHome_5c99c8["attachHome"]
attachLearningMap_b10609["attachLearningMap"]
attachPrerequisites_752261["attachPrerequisites"]
attachSearchToggle_9fba5f["attachSearchToggle"]
backdrop_147b1f[["backdrop"]]
bar_5663b1[["bar"]]
bindRail_57f1cf["bindRail"]
button_41ff9c[["button"]]
cancel_2afa57["cancel"]
cellOf_258a63["cellOf"]
centredTop_43b73d["centredTop"]
chapterOf_639bd3["chapterOf"]
citedPanelOf_3c5a7d["citedPanelOf"]
clearChildren_5ce3d4["clearChildren"]
close_611acf["close"]
closeButton_7f249e[["closeButton"]]
container_6778f7[["container"]]
copyrightText_22cf41["copyrightText"]
countUp_47d887["countUp"]
createAnchorLink_2eb8af["createAnchorLink"]
createBackdrop_6b20f7["createBackdrop"]
createChapterPanel_7d8591["createChapterPanel"]
createCloseButton_515871["createCloseButton"]
createDialog_3183a9["createDialog"]
createElement_5ef66e["createElement"]
createExternalLink_180026["createExternalLink"]
createFilterBox_66b414["createFilterBox"]
createLink_130943["createLink"]
createPageLink_63b616["createPageLink"]
declarationOf_3e2244["declarationOf"]
declarations_1e73ce[["declarations"]]
declareStyle_6e01c9["declareStyle"]
details_768a94[["details"]]
dispose_b69906["dispose"]
document_2367c9[["document"]]
ease_2d3d24["ease"]
easeOut_4be444["easeOut"]
edgeNode_1cca50["edgeNode"]
element_52d001[["element"]]
emitEvent_539fa0["emitEvent"]
entryY_7c7908["entryY"]
event_7e559a[["event"]]
existing_52546b[["existing"]]
expand_3e1974["expand"]
fetchPayload_3fae44["fetchPayload"]
field_7e6091[["field"]]
fragmentOf_255e12["fragmentOf"]
framedOf_25308f["framedOf"]
geometry_1cfe8f[["geometry"]]
glideBack_23eaf2["glideBack"]
held_22dd2c[["held"]]
hide_57e61d["hide"]
iconButton_5b578b["iconButton"]
input_7e99c8[["input"]]
isBox_450fd1["isBox"]
isDashed_130d5b["isDashed"]
isGeometry_33e8b6["isGeometry"]
isNamed_249cae["isNamed"]
isRecord_44087d["isRecord"]
isStaticRender_22789d["isStaticRender"]
item_22ddf7[["item"]]
jump_22de89[["jump"]]
jumpTo_68a635["jumpTo"]
labelledRow_35841d["labelledRow"]
layoutLearning_4b5f08["layoutLearning"]
light_1e5f40["light"]
lightRequired_23003f["lightRequired"]
link_22df6e[["link"]]
linkEnd_7927f9["linkEnd"]
listeners_777c1d[["listeners"]]
listPages_264794["listPages"]
loadContent_f33e5f["loadContent"]
LOADERS_817ff1[["LOADERS"]]
loadPayload_73f79d["loadPayload"]
loadReference_b0cadf["loadReference"]
loadReferences_77d4fb["loadReferences"]
main_22dfd8[["main"]]
markActive_23c92a["markActive"]
MARKS_7c85e8[["MARKS"]]
marksOf_747f23["marksOf"]
measurable_82b86a["measurable"]
metaRow_6b7eb2["metaRow"]
meter_7edd4a[["meter"]]
midpoint_51c9b4["midpoint"]
mountCite_743bd4["mountCite"]
mountCopyright_3c42b4["mountCopyright"]
mountHome_17c99b["mountHome"]
mountMenu_77e4c6["mountMenu"]
mountOverlay_5d48cd["mountOverlay"]
n1006_676045{"if"}
n1012_42443b["textContent"]
n1049_e00aa8["hook mouseover"]
n1053_6e952d{"ternary"}
n1054_24c337["hook addEventListener"]
n1089_3a4baa[["anatomyReference"]]
n1102_e00ae3["hook mouseout"]
n1154_e00aee["hook focusin"]
n1205_e00b27["hook focusout"]
n1238_6f83b0["open"]
n1244_229e8d[["load"]]
n1301_3b66d0["hook click"]
n1344_746769[["unsubscribe"]]
n1371_33e7a2[["dispose"]]
n1442_106743[["search"]]
n1588_6e9543[["remove"]]
n1706_3a4bc7[["withEvidence"]]
n2038_5d46c6[["overlay"]]
n2425_5d47d4["hook keydown"]
n2616_94bc2d["value"]
n2978_6760f9["lit"]
n3159_458209[["disarm"]]
n3748_424572["hook scroll"]
n3814_424576["hook resize"]
n4218_6761f3["hook visibilitychange"]
n4459_145ecf[["detach"]]
n504_3be5d3[["onQuery"]]
n649_4f9ca1[["listener"]]
n687_557238["className"]
n7162_45843b[["panel"]]
n847_b886cf["nonce"]
node_22e09f[["node"]]
nodes_7ef49a[["nodes"]]
nonceOf_72d8b3["nonceOf"]
numberAt_1d0a92["numberAt"]
observeCounts_4e352f["observeCounts"]
observer_5badff[["observer"]]
observeRail_277839["observeRail"]
onSearchPage_2146ba["onSearchPage"]
open_13f6d8["open"]
open_22e130[["open"]]
openButton_17f1f3[["openButton"]]
openSheet_5162db["openSheet"]
paceAt_63c6af["paceAt"]
pageFromPath_73300d["pageFromPath"]
pagePath_236be6["pagePath"]
pages_7f112a[["pages"]]
panelsOf_6937ce["panelsOf"]
parent_613c92[["parent"]]
pathOnly_afc730["pathOnly"]
pause_77e8c4["pause"]
payloadOfHref_72db42["payloadOfHref"]
payloadPath_16ef68["payloadPath"]
performance_77d011[["performance"]]
placedOf_513ef3["placedOf"]
placeStops_5c8d17["placeStops"]
plainMarkdown_472a3f["plainMarkdown"]
play_6f2d48["play"]
principleOf_71cda3["principleOf"]
progress_7df786["progress"]
queryPath_136232["queryPath"]
queryValue_2788ba["queryValue"]
rail_22e296[["rail"]]
railMeter_977af8["railMeter"]
reportFailure_5fe141["reportFailure"]
requestResults_727b55["requestResults"]
response_32345c[["response"]]
reveal_45e406["reveal"]
root_22e2d2[["root"]]
routeMap_7b0014["routeMap"]
scroller_1cc519["scroller"]
scrollToId_1d81cc["scrollToId"]
sectionsOf_3a7ad2["sectionsOf"]
segmentsOf_42779e["segmentsOf"]
settle_47f54d["settle"]
settleAfter_764578["settleAfter"]
shell_7f4b43[["shell"]]
shiftBlock_64acb3["shiftBlock"]
showButtons_2a1fa7["showButtons"]
showField_388c70["showField"]
sideFor_524df2["sideFor"]
sizes_7f4c28[["sizes"]]
spansOf_7217ca["spansOf"]
specOf_1cfc9d["specOf"]
subscribeEvent_6a3796["subscribeEvent"]
tabFromPath_668596["tabFromPath"]
target_6a913c[["target"]]
teardown_7b66f2["teardown"]
travel_5dc47a["travel"]
ts_27efcb["anatomy"]
viewOf_347798["viewOf"]
widestOf_4d0919["widestOf"]
window_721f3d[["window"]]
wire_34ecce["wire"]
withContext_3ceedd["withContext"]
z_more["plus 132 more"]
anchorOf_2186a8 --> n1053_6e952d
appendChildren_7f34c9 -->|append| parent_613c92
applyAttributes_7c55d7 -->|setAttribute| element_52d001
attachHome_5c99c8 --> n1371_33e7a2
attachHome_5c99c8 --> observeCounts_4e352f
attachHome_5c99c8 --> observeRail_277839
attachLearningMap_b10609 -->|addEventListener| document_2367c9
attachLearningMap_b10609 -->|removeEventListener| document_2367c9
attachLearningMap_b10609 --> ease_2d3d24
attachLearningMap_b10609 --> framedOf_25308f
attachLearningMap_b10609 -->|getPointAtLength| geometry_1cfe8f
attachLearningMap_b10609 -->|getTotalLength| geometry_1cfe8f
attachLearningMap_b10609 --> glideBack_23eaf2
attachLearningMap_b10609 --> light_1e5f40
attachLearningMap_b10609 --> marksOf_747f23
attachLearningMap_b10609 --> n1006_676045
attachLearningMap_b10609 -.->|writes| n2978_6760f9
attachLearningMap_b10609 ==>|visibilitychange| n4218_6761f3
attachLearningMap_b10609 --> numberAt_1d0a92
attachLearningMap_b10609 -->|disconnect| observer_5badff
attachLearningMap_b10609 -->|observe| observer_5badff
attachLearningMap_b10609 --> paceAt_63c6af
attachLearningMap_b10609 --> pause_77e8c4
attachLearningMap_b10609 -->|now| performance_77d011
attachLearningMap_b10609 --> play_6f2d48
attachLearningMap_b10609 --> settle_47f54d
attachLearningMap_b10609 --> spansOf_7217ca
attachLearningMap_b10609 --> widestOf_4d0919
attachPrerequisites_752261 --> hide_57e61d
attachPrerequisites_752261 --> lightRequired_23003f
attachPrerequisites_752261 ==>|addEventListener| n1054_24c337
attachPrerequisites_752261 --> n4459_145ecf
attachPrerequisites_752261 -->|addEventListener| target_6a913c
attachPrerequisites_752261 -->|removeEventListener| target_6a913c
attachSearchToggle_9fba5f -->|replaceChildren| bar_5663b1
attachSearchToggle_9fba5f --> cancel_2afa57
attachSearchToggle_9fba5f -->|addEventListener| closeButton_7f249e
attachSearchToggle_9fba5f --> createFilterBox_66b414
attachSearchToggle_9fba5f -->|addEventListener| field_7e6091
attachSearchToggle_9fba5f -->|focus| field_7e6091
attachSearchToggle_9fba5f --> iconButton_5b578b
attachSearchToggle_9fba5f --> n1006_676045
attachSearchToggle_9fba5f ==>|addEventListener| n1054_24c337
attachSearchToggle_9fba5f ==>|click| n1301_3b66d0
attachSearchToggle_9fba5f --> n1344_746769
attachSearchToggle_9fba5f -.->|writes| n2616_94bc2d
attachSearchToggle_9fba5f -->|addEventListener| openButton_17f1f3
attachSearchToggle_9fba5f --> queryValue_2788ba
attachSearchToggle_9fba5f --> requestResults_727b55
attachSearchToggle_9fba5f --> showButtons_2a1fa7
attachSearchToggle_9fba5f --> showField_388c70
attachSearchToggle_9fba5f --> subscribeEvent_6a3796
bindRail_57f1cf -->|addEventListener| main_22dfd8
bindRail_57f1cf -->|removeEventListener| main_22dfd8
bindRail_57f1cf -->|progress| meter_7edd4a
bindRail_57f1cf -->|refresh| meter_7edd4a
bindRail_57f1cf --> n1006_676045
bindRail_57f1cf --> n1053_6e952d
bindRail_57f1cf ==>|scroll| n3748_424572
bindRail_57f1cf ==>|resize| n3814_424576
bindRail_57f1cf -->|disconnect| sizes_7f4c28
bindRail_57f1cf -->|observe| sizes_7f4c28
bindRail_57f1cf -->|addEventListener| window_721f3d
bindRail_57f1cf -->|removeEventListener| window_721f3d
cancel_2afa57 --> n1006_676045
cancel_2afa57 --> n3159_458209
cellOf_258a63 --> n1006_676045
centredTop_43b73d -->|getBoundingClientRect| main_22dfd8
centredTop_43b73d -->|getBoundingClientRect| target_6a913c
chapterOf_639bd3 --> n1006_676045
chapterOf_639bd3 --> n1053_6e952d
chapterOf_639bd3 --> plainMarkdown_472a3f
chapterOf_639bd3 --> principleOf_71cda3
chapterOf_639bd3 --> sectionsOf_3a7ad2
citedPanelOf_3c5a7d -->|getElementById| document_2367c9
citedPanelOf_3c5a7d -->|getAttribute| link_22df6e
citedPanelOf_3c5a7d --> n1053_6e952d
citedPanelOf_3c5a7d -->|closest| node_22e09f
clearChildren_5ce3d4 -->|replaceChildren| parent_613c92
close_611acf -->|removeEventListener| document_2367c9
close_611acf -.->|remove| n1588_6e9543
close_611acf --> teardown_7b66f2
countUp_47d887 --> easeOut_4be444
countUp_47d887 --> n1006_676045
countUp_47d887 -.->|writes| n1012_42443b
countUp_47d887 -->|now| performance_77d011
createAnchorLink_2eb8af --> createElement_5ef66e
createAnchorLink_2eb8af -->|preventDefault| event_7e559a
createAnchorLink_2eb8af --> jumpTo_68a635
createAnchorLink_2eb8af -->|addEventListener| link_22df6e
createAnchorLink_2eb8af ==>|click| n1301_3b66d0
createAnchorLink_2eb8af --> specOf_1cfc9d
createBackdrop_6b20f7 -->|addEventListener| backdrop_147b1f
createBackdrop_6b20f7 --> createElement_5ef66e
createBackdrop_6b20f7 --> emitEvent_539fa0
createBackdrop_6b20f7 --> n1006_676045
createBackdrop_6b20f7 ==>|click| n1301_3b66d0
createChapterPanel_7d8591 --> labelledRow_35841d
createChapterPanel_7d8591 --> metaRow_6b7eb2
createChapterPanel_7d8591 --> n1053_6e952d
createCloseButton_515871 -->|addEventListener| button_41ff9c
createCloseButton_515871 --> createElement_5ef66e
createCloseButton_515871 --> emitEvent_539fa0
createCloseButton_515871 ==>|click| n1301_3b66d0
createDialog_3183a9 --> createCloseButton_515871
createDialog_3183a9 --> createElement_5ef66e
createElement_5ef66e --> appendChildren_7f34c9
createElement_5ef66e --> applyAttributes_7c55d7
createElement_5ef66e -->|createElement| document_2367c9
createElement_5ef66e --> n1006_676045
createElement_5ef66e -.->|writes| n1012_42443b
createElement_5ef66e -.->|writes| n687_557238
createExternalLink_180026 --> createElement_5ef66e
createExternalLink_180026 --> specOf_1cfc9d
createFilterBox_66b414 --> createElement_5ef66e
createFilterBox_66b414 -->|addEventListener| input_7e99c8
createFilterBox_66b414 ==>|addEventListener| n1054_24c337
createFilterBox_66b414 --> n504_3be5d3
createLink_130943 --> createAnchorLink_2eb8af
createLink_130943 --> createExternalLink_180026
createLink_130943 --> createPageLink_63b616
createLink_130943 --> n1006_676045
createLink_130943 --> pageFromPath_73300d
createPageLink_63b616 --> anchorOf_2186a8
createPageLink_63b616 --> createElement_5ef66e
createPageLink_63b616 --> emitEvent_539fa0
createPageLink_63b616 -->|preventDefault| event_7e559a
createPageLink_63b616 --> jumpTo_68a635
createPageLink_63b616 -->|addEventListener| link_22df6e
createPageLink_63b616 --> n1006_676045
createPageLink_63b616 ==>|click| n1301_3b66d0
createPageLink_63b616 --> specOf_1cfc9d
createPageLink_63b616 --> withContext_3ceedd
declarationOf_3e2244 -->|get| declarations_1e73ce
declarationOf_3e2244 -->|set| declarations_1e73ce
declarationOf_3e2244 --> n1006_676045
declarationOf_3e2244 -->|insertRule| open_22e130
declarationOf_3e2244 --> openSheet_5162db
declareStyle_6e01c9 --> declarationOf_3e2244
edgeNode_1cca50 --> createLink_130943
edgeNode_1cca50 --> n1053_6e952d
emitEvent_539fa0 -->|get| listeners_777c1d
emitEvent_539fa0 --> n649_4f9ca1
entryY_7c7908 --> n1006_676045
entryY_7c7908 --> n1053_6e952d
expand_3e1974 -->|dispatchEvent| details_768a94
expand_3e1974 --> n1006_676045
expand_3e1974 -.->|writes| n1238_6f83b0
fetchPayload_3fae44 --> n1006_676045
fetchPayload_3fae44 --> reportFailure_5fe141
fetchPayload_3fae44 -->|json| response_32345c
fragmentOf_255e12 --> n1053_6e952d
framedOf_25308f --> isGeometry_33e8b6
framedOf_25308f --> isRecord_44087d
framedOf_25308f --> measurable_82b86a
framedOf_25308f --> n1006_676045
framedOf_25308f --> n1053_6e952d
glideBack_23eaf2 --> ease_2d3d24
glideBack_23eaf2 --> n1006_676045
hide_57e61d --> cancel_2afa57
hide_57e61d --> clearChildren_5ce3d4
hide_57e61d --> lightRequired_23003f
hide_57e61d -.->|remove| n1588_6e9543
iconButton_5b578b --> createElement_5ef66e
isBox_450fd1 --> isRecord_44087d
isDashed_130d5b --> isRecord_44087d
isGeometry_33e8b6 --> isRecord_44087d
jumpTo_68a635 --> scrollToId_1d81cc
labelledRow_35841d --> createElement_5ef66e
layoutLearning_4b5f08 --> cellOf_258a63
layoutLearning_4b5f08 --> entryY_7c7908
layoutLearning_4b5f08 --> placeStops_5c8d17
layoutLearning_4b5f08 --> shiftBlock_64acb3
layoutLearning_4b5f08 --> sideFor_524df2
light_1e5f40 --> n1006_676045
light_1e5f40 -.->|writes| n2978_6760f9
lightRequired_23003f -->|get| nodes_7ef49a
linkEnd_7927f9 --> n1053_6e952d
listPages_264794 -->|all| pages_7f112a
loadContent_f33e5f --> chapterOf_639bd3
loadContent_f33e5f --> fragmentOf_255e12
loadContent_f33e5f --> loadPayload_73f79d
loadContent_f33e5f --> loadReferences_77d4fb
loadContent_f33e5f --> n1006_676045
loadContent_f33e5f --> n1053_6e952d
loadContent_f33e5f --> n1089_3a4baa
loadContent_f33e5f --> payloadOfHref_72db42
loadPayload_73f79d --> fetchPayload_3fae44
loadPayload_73f79d -->|delete| held_22dd2c
loadPayload_73f79d -->|get| held_22dd2c
loadPayload_73f79d -->|set| held_22dd2c
loadPayload_73f79d --> n1006_676045
loadReference_b0cadf --> loadContent_f33e5f
loadReference_b0cadf --> n1006_676045
loadReference_b0cadf --> n1706_3a4bc7
loadReferences_77d4fb -->|get| LOADERS_817ff1
loadReferences_77d4fb --> n1053_6e952d
loadReferences_77d4fb --> n1244_229e8d
markActive_23c92a -->|getAttribute| item_22ddf7
markActive_23c92a -->|setAttribute| item_22ddf7
markActive_23c92a --> n1053_6e952d
marksOf_747f23 -->|getPointAtLength| geometry_1cfe8f
marksOf_747f23 --> n1006_676045
measurable_82b86a --> isBox_450fd1
measurable_82b86a --> isDashed_130d5b
metaRow_6b7eb2 --> createElement_5ef66e
metaRow_6b7eb2 --> edgeNode_1cca50
metaRow_6b7eb2 --> n1006_676045
midpoint_51c9b4 -->|getBoundingClientRect| element_52d001
mountCite_743bd4 --> citedPanelOf_3c5a7d
mountCite_743bd4 -->|addEventListener| document_2367c9
mountCite_743bd4 -->|removeEventListener| document_2367c9
mountCite_743bd4 ==>|mouseover| n1049_e00aa8
mountCite_743bd4 ==>|mouseout| n1102_e00ae3
mountCite_743bd4 ==>|focusin| n1154_e00aee
mountCite_743bd4 ==>|focusout| n1205_e00b27
mountCite_743bd4 -.->|remove| n1588_6e9543
mountCopyright_3c42b4 -->|replaceChildren| container_6778f7
mountCopyright_3c42b4 --> copyrightText_22cf41
mountCopyright_3c42b4 -.->|writes| n1012_42443b
mountHome_17c99b --> dispose_b69906
mountHome_17c99b --> n1053_6e952d
mountHome_17c99b --> n1344_746769
mountHome_17c99b --> subscribeEvent_6a3796
mountHome_17c99b --> wire_34ecce
mountMenu_77e4c6 --> attachSearchToggle_9fba5f
mountMenu_77e4c6 -->|replaceChildren| container_6778f7
mountMenu_77e4c6 --> createElement_5ef66e
mountMenu_77e4c6 --> listPages_264794
mountMenu_77e4c6 --> markActive_23c92a
mountMenu_77e4c6 --> n1344_746769
mountMenu_77e4c6 -->|dispose| n1442_106743
mountMenu_77e4c6 -.->|dispose| n1442_106743
mountMenu_77e4c6 --> subscribeEvent_6a3796
mountOverlay_5d48cd --> close_611acf
mountOverlay_5d48cd --> n1006_676045
mountOverlay_5d48cd --> n1371_33e7a2
mountOverlay_5d48cd --> open_13f6d8
mountOverlay_5d48cd --> subscribeEvent_6a3796
nonceOf_72d8b3 -->|querySelector| document_2367c9
nonceOf_72d8b3 --> n1053_6e952d
numberAt_1d0a92 --> n1053_6e952d
observeCounts_4e352f --> countUp_47d887
observeCounts_4e352f -->|unobserve| held_22dd2c
observeCounts_4e352f --> n1006_676045
observeCounts_4e352f -->|disconnect| observer_5badff
observeCounts_4e352f -->|observe| observer_5badff
observeCounts_4e352f -->|querySelectorAll| root_22e2d2
observeRail_277839 --> bindRail_57f1cf
observeRail_277839 -->|getElementById| document_2367c9
observeRail_277839 --> n1006_676045
observeRail_277839 --> railMeter_977af8
observeRail_277839 -->|querySelector| root_22e2d2
observeRail_277839 -->|querySelectorAll| root_22e2d2
onSearchPage_2146ba --> pageFromPath_73300d
open_13f6d8 --> createBackdrop_6b20f7
open_13f6d8 --> createDialog_3183a9
open_13f6d8 --> createElement_5ef66e
open_13f6d8 -->|addEventListener| document_2367c9
open_13f6d8 ==>|keydown| n2425_5d47d4
open_13f6d8 --> reveal_45e406
openSheet_5162db --> createElement_5ef66e
openSheet_5162db --> isStaticRender_22789d
openSheet_5162db --> n1006_676045
openSheet_5162db -.->|writes| n847_b886cf
openSheet_5162db --> nonceOf_72d8b3
paceAt_63c6af --> n1053_6e952d
pageFromPath_73300d --> segmentsOf_42779e
pagePath_236be6 --> n1053_6e952d
panelsOf_6937ce --> createChapterPanel_7d8591
panelsOf_6937ce --> n1053_6e952d
pathOnly_afc730 --> n1053_6e952d
payloadOfHref_72db42 --> pageFromPath_73300d
payloadOfHref_72db42 --> payloadPath_16ef68
payloadOfHref_72db42 --> tabFromPath_668596
payloadPath_16ef68 --> n1053_6e952d
placedOf_513ef3 --> n1053_6e952d
placedOf_513ef3 -->|querySelector| shell_7f4b43
placeStops_5c8d17 --> n1053_6e952d
plainMarkdown_472a3f --> linkEnd_7927f9
plainMarkdown_472a3f -->|has| MARKS_7c85e8
plainMarkdown_472a3f --> n1006_676045
plainMarkdown_472a3f --> n1053_6e952d
play_6f2d48 --> n1006_676045
play_6f2d48 -->|now| performance_77d011
principleOf_71cda3 --> n1006_676045
principleOf_71cda3 --> plainMarkdown_472a3f
progress_7df786 --> declareStyle_6e01c9
progress_7df786 -->|getBoundingClientRect| main_22dfd8
progress_7df786 --> n1006_676045
progress_7df786 -->|getBoundingClientRect| rail_22e296
queryPath_136232 --> pagePath_236be6
railMeter_977af8 -->|getBoundingClientRect| anchor_3f2242
railMeter_977af8 --> declareStyle_6e01c9
railMeter_977af8 -->|getBoundingClientRect| main_22dfd8
railMeter_977af8 --> midpoint_51c9b4
railMeter_977af8 --> n1006_676045
railMeter_977af8 --> progress_7df786
railMeter_977af8 -->|getBoundingClientRect| rail_22e296
requestResults_727b55 --> emitEvent_539fa0
requestResults_727b55 --> n1006_676045
requestResults_727b55 --> onSearchPage_2146ba
requestResults_727b55 --> queryPath_136232
reveal_45e406 --> cancel_2afa57
reveal_45e406 --> clearChildren_5ce3d4
reveal_45e406 --> expand_3e1974
reveal_45e406 --> hide_57e61d
reveal_45e406 --> loadReference_b0cadf
reveal_45e406 --> n1006_676045
reveal_45e406 -->|append| n7162_45843b
reveal_45e406 --> panelsOf_6937ce
reveal_45e406 -->|closest| target_6a913c
reveal_45e406 -->|querySelectorAll| target_6a913c
routeMap_7b0014 --> emitEvent_539fa0
routeMap_7b0014 -->|preventDefault| event_7e559a
routeMap_7b0014 -->|getAttribute| jump_22de89
routeMap_7b0014 --> n1006_676045
routeMap_7b0014 --> n1053_6e952d
routeMap_7b0014 ==>|click| n1301_3b66d0
routeMap_7b0014 --> pageFromPath_73300d
routeMap_7b0014 -->|addEventListener| shell_7f4b43
routeMap_7b0014 -->|removeEventListener| shell_7f4b43
routeMap_7b0014 -->|closest| target_6a913c
scroller_1cc519 -->|getElementById| document_2367c9
scrollToId_1d81cc -->|getElementById| document_2367c9
scrollToId_1d81cc --> n1006_676045
scrollToId_1d81cc --> reveal_45e406
scrollToId_1d81cc --> scroller_1cc519
scrollToId_1d81cc --> settleAfter_764578
scrollToId_1d81cc --> travel_5dc47a
sectionsOf_3a7ad2 --> n1006_676045
segmentsOf_42779e --> pathOnly_afc730
settle_47f54d --> cancel_2afa57
settle_47f54d --> glideBack_23eaf2
settle_47f54d --> n1006_676045
settle_47f54d --> paceAt_63c6af
settleAfter_764578 -->|addEventListener| main_22dfd8
settleAfter_764578 -->|removeEventListener| main_22dfd8
settleAfter_764578 --> n1006_676045
settleAfter_764578 ==>|addEventListener| n1054_24c337
settleAfter_764578 --> travel_5dc47a
settleAfter_764578 -->|setTimeout| window_721f3d
showButtons_2a1fa7 -->|replaceChildren| bar_5663b1
showButtons_2a1fa7 --> cancel_2afa57
showField_388c70 -->|replaceChildren| bar_5663b1
showField_388c70 -->|focus| field_7e6091
showField_388c70 -.->|writes| n2616_94bc2d
spansOf_7217ca --> n1006_676045
specOf_1cfc9d --> n1053_6e952d
subscribeEvent_6a3796 -->|add| existing_52546b
subscribeEvent_6a3796 -->|delete| existing_52546b
subscribeEvent_6a3796 --> isNamed_249cae
subscribeEvent_6a3796 -->|get| listeners_777c1d
subscribeEvent_6a3796 -->|set| listeners_777c1d
subscribeEvent_6a3796 --> n1006_676045
subscribeEvent_6a3796 --> n649_4f9ca1
tabFromPath_668596 --> segmentsOf_42779e
teardown_7b66f2 -.->|remove| n1588_6e9543
teardown_7b66f2 -->|remove| n2038_5d46c6
teardown_7b66f2 -.->|remove| n2038_5d46c6
travel_5dc47a --> centredTop_43b73d
travel_5dc47a -->|scrollTo| main_22dfd8
travel_5dc47a --> n1006_676045
ts_27efcb -->|getElementById| document_2367c9
ts_27efcb --> mountCite_743bd4
ts_27efcb --> mountCopyright_3c42b4
ts_27efcb --> mountHome_17c99b
ts_27efcb --> mountMenu_77e4c6
ts_27efcb --> mountOverlay_5d48cd
ts_27efcb --> n1006_676045
ts_27efcb --> n1371_33e7a2
viewOf_347798 --> layoutLearning_4b5f08
viewOf_347798 --> n1006_676045
viewOf_347798 --> n1053_6e952d
viewOf_347798 --> placedOf_513ef3
viewOf_347798 -->|querySelector| shell_7f4b43
wire_34ecce --> attachHome_5c99c8
wire_34ecce --> attachLearningMap_b10609
wire_34ecce --> attachPrerequisites_752261
wire_34ecce -->|querySelector| main_22dfd8
wire_34ecce --> n1006_676045
wire_34ecce --> n1053_6e952d
wire_34ecce --> n1371_33e7a2
wire_34ecce --> routeMap_7b0014
wire_34ecce --> viewOf_347798
withContext_3ceedd --> n1006_676045
classDef kCollab stroke:#7a5c1e,stroke-width:2px;
classDef kEntry stroke:#2f6f4f,stroke-width:2px;
classDef kGate stroke:#8a3324,stroke-width:2px;
classDef kHook stroke:#3a5a8a,stroke-width:2px;
classDef kMethod stroke:#555555,stroke-width:2px;
classDef kState stroke:#5a3a8a,stroke-width:2px;
class anchor_3f2242,backdrop_147b1f,bar_5663b1,button_41ff9c,closeButton_7f249e,container_6778f7,declarations_1e73ce,details_768a94,document_2367c9,element_52d001,event_7e559a,existing_52546b,field_7e6091,geometry_1cfe8f,held_22dd2c,input_7e99c8,item_22ddf7,jump_22de89,link_22df6e,listeners_777c1d,LOADERS_817ff1,main_22dfd8,MARKS_7c85e8,meter_7edd4a,n1089_3a4baa,n1244_229e8d,n1344_746769,n1371_33e7a2,n1442_106743,n1588_6e9543,n1706_3a4bc7,n2038_5d46c6,n3159_458209,n4459_145ecf,n504_3be5d3,n649_4f9ca1,n7162_45843b,node_22e09f,nodes_7ef49a,observer_5badff,open_22e130,openButton_17f1f3,pages_7f112a,parent_613c92,performance_77d011,rail_22e296,response_32345c,root_22e2d2,shell_7f4b43,sizes_7f4c28,target_6a913c,window_721f3d kCollab;
class ts_27efcb kEntry;
class n1006_676045,n1053_6e952d kGate;
class n1049_e00aa8,n1054_24c337,n1102_e00ae3,n1154_e00aee,n1205_e00b27,n1301_3b66d0,n2425_5d47d4,n3748_424572,n3814_424576,n4218_6761f3 kHook;
class anchorOf_2186a8,appendChildren_7f34c9,applyAttributes_7c55d7,attachHome_5c99c8,attachLearningMap_b10609,attachPrerequisites_752261,attachSearchToggle_9fba5f,bindRail_57f1cf,cancel_2afa57,cellOf_258a63,centredTop_43b73d,chapterOf_639bd3,citedPanelOf_3c5a7d,clearChildren_5ce3d4,close_611acf,copyrightText_22cf41,countUp_47d887,createAnchorLink_2eb8af,createBackdrop_6b20f7,createChapterPanel_7d8591,createCloseButton_515871,createDialog_3183a9,createElement_5ef66e,createExternalLink_180026,createFilterBox_66b414,createLink_130943,createPageLink_63b616,declarationOf_3e2244,declareStyle_6e01c9,dispose_b69906,ease_2d3d24,easeOut_4be444,edgeNode_1cca50,emitEvent_539fa0,entryY_7c7908,expand_3e1974,fetchPayload_3fae44,fragmentOf_255e12,framedOf_25308f,glideBack_23eaf2,hide_57e61d,iconButton_5b578b,isBox_450fd1,isDashed_130d5b,isGeometry_33e8b6,isNamed_249cae,isRecord_44087d,isStaticRender_22789d,jumpTo_68a635,labelledRow_35841d,layoutLearning_4b5f08,light_1e5f40,lightRequired_23003f,linkEnd_7927f9,listPages_264794,loadContent_f33e5f,loadPayload_73f79d,loadReference_b0cadf,loadReferences_77d4fb,markActive_23c92a,marksOf_747f23,measurable_82b86a,metaRow_6b7eb2,midpoint_51c9b4,mountCite_743bd4,mountCopyright_3c42b4,mountHome_17c99b,mountMenu_77e4c6,mountOverlay_5d48cd,nonceOf_72d8b3,numberAt_1d0a92,observeCounts_4e352f,observeRail_277839,onSearchPage_2146ba,open_13f6d8,openSheet_5162db,paceAt_63c6af,pageFromPath_73300d,pagePath_236be6,panelsOf_6937ce,pathOnly_afc730,pause_77e8c4,payloadOfHref_72db42,payloadPath_16ef68,placedOf_513ef3,placeStops_5c8d17,plainMarkdown_472a3f,play_6f2d48,principleOf_71cda3,progress_7df786,queryPath_136232,queryValue_2788ba,railMeter_977af8,reportFailure_5fe141,requestResults_727b55,reveal_45e406,routeMap_7b0014,scroller_1cc519,scrollToId_1d81cc,sectionsOf_3a7ad2,segmentsOf_42779e,settle_47f54d,settleAfter_764578,shiftBlock_64acb3,showButtons_2a1fa7,showField_388c70,sideFor_524df2,spansOf_7217ca,specOf_1cfc9d,subscribeEvent_6a3796,tabFromPath_668596,teardown_7b66f2,travel_5dc47a,viewOf_347798,widestOf_4d0919,wire_34ecce,withContext_3ceedd kMethod;
class n1012_42443b,n1238_6f83b0,n2616_94bc2d,n2978_6760f9,n687_557238,n847_b886cf kState;
```

## Containers on the spine

Every file on the tree tab carries its subject, its concern and, where the name declares one, its variant, read off the file name as described in [placement is a grammar](11-Methodology.Build#placement-is-a-grammar), and every concern is tagged to a layer of [the layer spine](15-Architecture.Model#the-layer-spine). The layers the tree lands on are shown in [C1·a the layers](#containers-on-the-spine-panel-a), and what moves between the containers at runtime in [C1·b data flow](#containers-on-the-spine-panel-b).

### Roles, slots and layers

A folder's role is read from its depth and its name. The first folder under the member is a container, a folder whose name is a concern folder is a concern, and anything between is a subject folder that exists only because two sets of one concern must not merge. A file whose name the grammar cannot parse carries no slots and no layer, and the page says so rather than guessing one.

The layer a file lands on is a derivation from its concern and never a fact written by hand, which is why the same file shows the same layer on this page and in every check that reads the tree. A folder shows the layer of its concern, and a container shows none, because a container groups by axis and not by layer.

C1·a the layers

```text
configuration
constants: infrastructure
icons: infrastructure
strings: product
core
analyzers: processing
assets: infrastructure
buses: infrastructure
converters: processing
factories: infrastructure
ids: infrastructure
listeners: application
loaders: infrastructure
matchers: processing
normalizers: processing
observers: application
predicates: infrastructure
registries: infrastructure
reporters: operations
stores: application
domain
converters: processing
loaders: infrastructure
models: domain
registries: infrastructure
presentation
components: product
effects: product
records: domain
renderers: product
styles: product
tokens: product
views: product
widgets: product
runtime
coordinators: application
entrypoints: runtime
types
```

C1·b data flow

```mermaid
---
config:
layout: elk
---
flowchart TD
accTitle: anatomy data flow
accDescr: construction and data-flow dependency wiring resolved from source
applyHead_fe69ab["applyHead"]
attachLearningMap_b10609["attachLearningMap"]
attachSearchToggle_9fba5f["attachSearchToggle"]
countUp_47d887["countUp"]
createElement_5ef66e["createElement"]
expand_3e1974["expand"]
flash_b5a2f4["flash"]
light_1e5f40["light"]
mountCopyright_3c42b4["mountCopyright"]
n1012_42443b["textContent"]
n1238_6f83b0["open"]
n2616_94bc2d["value"]
n2978_6760f9["lit"]
n687_557238["className"]
n7095_4945bd["title"]
n847_b886cf["nonce"]
nodeText_491e0e["nodeText"]
openSheet_5162db["openSheet"]
showField_388c70["showField"]
applyHead_fe69ab -.->|writes| n1012_42443b
applyHead_fe69ab -.->|writes| n7095_4945bd
attachLearningMap_b10609 -.->|writes| n2978_6760f9
attachSearchToggle_9fba5f -.->|writes| n2616_94bc2d
countUp_47d887 -.->|writes| n1012_42443b
createElement_5ef66e -.->|writes| n1012_42443b
createElement_5ef66e -.->|writes| n687_557238
expand_3e1974 -.->|writes| n1238_6f83b0
flash_b5a2f4 -.->|writes| n687_557238
light_1e5f40 -.->|writes| n2978_6760f9
mountCopyright_3c42b4 -.->|writes| n1012_42443b
nodeText_491e0e -.->|writes| n1012_42443b
openSheet_5162db -.->|writes| n847_b886cf
showField_388c70 -.->|writes| n2616_94bc2d
classDef kCollab stroke:#7a5c1e,stroke-width:2px;
classDef kEntry stroke:#2f6f4f,stroke-width:2px;
classDef kGate stroke:#8a3324,stroke-width:2px;
classDef kHook stroke:#3a5a8a,stroke-width:2px;
classDef kMethod stroke:#555555,stroke-width:2px;
classDef kState stroke:#5a3a8a,stroke-width:2px;
class applyHead_fe69ab,attachLearningMap_b10609,attachSearchToggle_9fba5f,countUp_47d887,createElement_5ef66e,expand_3e1974,flash_b5a2f4,light_1e5f40,mountCopyright_3c42b4,nodeText_491e0e,openSheet_5162db,showField_388c70 kMethod;
class n1012_42443b,n1238_6f83b0,n2616_94bc2d,n2978_6760f9,n687_557238,n7095_4945bd,n847_b886cf kState;
```

## What the diagnoses found

The diagnoses are the schema applied to the graph, and they look for a call cycle, a definition nothing consumes, a definition declared twice, a file that reaches across too many concerns, and an import cycle between modules. What they found is shown in [D1·a the findings](#what-the-diagnoses-found-panel-a), where a zero is a measured zero, as described in [unknown is not pass](12-Methodology.Verify#unknown-is-not-pass). One concern folder's walk is shown in a walk.

### What the schema can say

Each diagnosis names the control whose absence lets the decay in, as described in [an anti-pattern is a decay path](17-Architecture.Decay#an-anti-pattern-is-a-decay-path), and carries the remedy that reverses it. A finding on this page lands on the file it names, in that file's record on the tree tab, so the reader can open the walk and the source the finding is about.

A diagnosis that runs and finds nothing is different from one that never ran, as described in [the honest gaps](14-Methodology.Ship#the-honest-gaps) on the architecture page. The diagnoses here are the ones the parser runs on every build, and a predicate the method calls for that this parser does not compute is declared absent on that page, never assumed clean here.

D1·a the findings

```text
Every diagnosis ran over the whole tree and reported nothing, so there is no call cycle, import cycle, dead definition, duplicate or reach across a concern.
```

D1·b a walk 14 steps

## Reading a walk

A walk lays every meaningful syntax node of a file on a hexagonal grid in the order the parser met them, so a file is a path the eye can follow, going down when the code nests, up when it returns and sideways when it continues. The states are shown in [E1·a the legend](#reading-a-walk-panel-a), which marks what declares, what calls, what writes, what reads, what branches and what merely holds structure.

### States, arrows and cells

The arrows mark the direction every few steps, and a flagged cell carries the severity of the finding that flagged it. Every cell is a reference into the data the walk ships beside it, so the vector stays a shape and the text lives in a file the page reads by reference, the same way a code panel is cited from the prose.

A walk pans by dragging and zooms by scrolling, and selecting a cell shows its file and line, its syntax kind and its text. A folder's walk is its files in order, and a file's walk is that file alone, so the tree can be read at either scale. A walk shows syntax and never semantics. What a call resolves to comes from the call graph, which the definitions beside each file show.

E1·a the legend

```text
declare: declare
call: call
write: write
read: read
control: control
structure: structure
```

---

[Schema](25-Ontology.Schema) · [FAQ](27-FAQ)

# Anatomy — Bane's Lab

> The anatomy page publishes the client source of this site as it is on disk, parsed on every build, with every folder and file, its statistics, its syntax tree, its definitions and their calls, and the problems the parser found.

Canonical: https://banes-lab.com/anatomy

# The Anatomy

Source trees, walks and definitions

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

Files 522

Lines of code 106798

Definitions 5074

Exported 3082

Callable 1140

Call edges 1511

Unresolved calls 100

Resolution rate 0.94

Highest in-degree 203

Highest out-degree 15

isolated flow 4162

relay flow 357

leaf flow 280

entry flow 275

Findings no anomalies

A1·b the import graph

```mermaid
flowchart LR
n_configuration["configuration"]
n_core["core"]
n_domain["domain"]
n_presentation["presentation"]
n_runtime["runtime"]
n_types["types"]
n_configuration -- 194 imports --> n_core
n_configuration -- 28 imports --> n_domain
n_configuration -- 111 imports --> n_types
n_core -- 60 imports --> n_configuration
n_core -- 91 imports --> n_types
n_domain -- 106 imports --> n_configuration
n_domain -- 56 imports --> n_core
n_domain -- 92 imports --> n_types
n_presentation -- 244 imports --> n_configuration
n_presentation -- 201 imports --> n_core
n_presentation -- 34 imports --> n_domain
n_presentation -- 119 imports --> n_types
n_runtime -- 1 import --> n_configuration
n_runtime -- 8 imports --> n_core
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
n_root["root · 522 files"]
n_configuration["configuration · 167 files"]
n_core["core · 127 files"]
n_domain["domain · 41 files"]
n_presentation["presentation · 139 files"]
n_runtime["runtime · 2 files"]
n_types["types · 39 files"]
n_root --> n_configuration
n_root --> n_core
n_root --> n_domain
n_root --> n_presentation
n_root --> n_runtime
n_root --> n_types
n_configuration_constants["constants · 37 files · infrastructure"]
n_configuration_icons["icons · 28 files · infrastructure"]
n_configuration_strings["strings · 102 files · product"]
n_configuration --> n_configuration_constants
n_configuration --> n_configuration_icons
n_configuration --> n_configuration_strings
n_core_analyzers["analyzers · 4 files · processing"]
n_core_assets["assets · 5 files · infrastructure"]
n_core_buses["buses · 1 file · infrastructure"]
n_core_converters["converters · 11 files · processing"]
n_core_factories["factories · 2 files · infrastructure"]
n_core_generated["generated · 48 files"]
n_core_ids["ids · 33 files · infrastructure"]
n_core_loaders["loaders · 4 files · infrastructure"]
n_core_matchers["matchers · 3 files · processing"]
n_core_normalizers["normalizers · 3 files · processing"]
n_core_observers["observers · 5 files · application"]
n_core_predicates["predicates · 3 files · infrastructure"]
n_core_registries["registries · 3 files · infrastructure"]
n_core_reporters["reporters · 1 file · operations"]
n_core_stores["stores · 1 file · application"]
n_core --> n_core_analyzers
n_core --> n_core_assets
n_core --> n_core_buses
n_core --> n_core_converters
n_core --> n_core_factories
n_core --> n_core_generated
n_core --> n_core_ids
n_core --> n_core_loaders
n_core --> n_core_matchers
n_core --> n_core_normalizers
n_core --> n_core_observers
n_core --> n_core_predicates
n_core --> n_core_registries
n_core --> n_core_reporters
n_core --> n_core_stores
n_domain_converters["converters · 35 files · processing"]
n_domain_loaders["loaders · 4 files · infrastructure"]
n_domain_registries["registries · 2 files · infrastructure"]
n_domain --> n_domain_converters
n_domain --> n_domain_loaders
n_domain --> n_domain_registries
n_presentation_components["components · 21 files · product"]
n_presentation_effects["effects · 5 files · product"]
n_presentation_generated["generated · 1 file"]
n_presentation_records["records · 13 files · domain"]
n_presentation_renderers["renderers · 33 files · product"]
n_presentation_styles["styles · 36 files · product"]
n_presentation_timers["timers · 1 file · runtime"]
n_presentation_tokens["tokens · 9 files · product"]
n_presentation_views["views · 12 files · product"]
n_presentation_widgets["widgets · 8 files · product"]
n_presentation --> n_presentation_components
n_presentation --> n_presentation_effects
n_presentation --> n_presentation_generated
n_presentation --> n_presentation_records
n_presentation --> n_presentation_renderers
n_presentation --> n_presentation_styles
n_presentation --> n_presentation_timers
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
aimOf_4be6db["aimOf"]
anatomyRecord_724ae1["anatomyRecord"]
anchor_3f2242[["anchor"]]
appendChildren_7f34c9["appendChildren"]
applyAttributes_7c55d7["applyAttributes"]
attachHome_5fcce9["attachHome"]
attachLearningMap_25461e["attachLearningMap"]
attachPrerequisites_660330["attachPrerequisites"]
attachSearchToggle_54e8cc["attachSearchToggle"]
backdrop_147b1f[["backdrop"]]
bar_5663b1[["bar"]]
bindRail_30ee6d["bindRail"]
bracketedAt_6343f3["bracketedAt"]
button_41ff9c[["button"]]
cameraFit_239396["cameraFit"]
cancel_484380["cancel"]
cellOf_6d59ed["cellOf"]
centredTop_60d94d["centredTop"]
chapterOf_6db30a["chapterOf"]
chunkKeyOf_748597["chunkKeyOf"]
citedPanelOf_313592["citedPanelOf"]
clearChildren_5ce3d4["clearChildren"]
close_611acf["close"]
closeButton_7f249e[["closeButton"]]
container_6778f7[["container"]]
copyrightText_22cf41["copyrightText"]
countUp_795530["countUp"]
createAnchorLink_55275a["createAnchorLink"]
createBackdrop_6b20f7["createBackdrop"]
createChapterPanel_1dc11d["createChapterPanel"]
createCloseButton_515871["createCloseButton"]
createDialog_3183a9["createDialog"]
createElement_5ef66e["createElement"]
createFilterBox_66b414["createFilterBox"]
createLink_7ca168["createLink"]
declarationOf_3e2244["declarationOf"]
declarations_1e73ce[["declarations"]]
declareStyle_6e01c9["declareStyle"]
details_768a94[["details"]]
document_2367c9[["document"]]
ease_35c89b["ease"]
easeOut_3f0cc5["easeOut"]
edgeNode_46861f["edgeNode"]
element_52d001[["element"]]
emitEvent_539fa0["emitEvent"]
entryY_a5e721["entryY"]
event_7e559a[["event"]]
existing_52546b[["existing"]]
expand_4c2cd1["expand"]
fetchPayload_3fae44["fetchPayload"]
field_7e6091[["field"]]
fragmentOf_70201e["fragmentOf"]
framedOf_29a045["framedOf"]
geometry_1cfe8f[["geometry"]]
glideBack_2dd69c["glideBack"]
graphRelations_38d0d0["graphRelations"]
held_22dd2c[["held"]]
hide_10fa9a["hide"]
iconButton_50185e["iconButton"]
input_7e99c8[["input"]]
isBox_323ab4["isBox"]
isDashed_5a1718["isDashed"]
isGeometry_211381["isGeometry"]
isNamed_249cae["isNamed"]
isRecord_722f49["isRecord"]
isStaticRender_22789d["isStaticRender"]
item_22ddf7[["item"]]
jumpTo_3fd97e["jumpTo"]
labelledRow_5ca586["labelledRow"]
layoutLearning_3b6601["layoutLearning"]
light_39cc87["light"]
lightRequired_62cd83["lightRequired"]
link_22df6e[["link"]]
listeners_777c1d[["listeners"]]
listPages_264794["listPages"]
loadContent_619503["loadContent"]
LOADERS_817ff1[["LOADERS"]]
loadPayload_73f79d["loadPayload"]
loadReference_2c282c["loadReference"]
loadReferences_70047d["loadReferences"]
main_22dfd8[["main"]]
markActive_23c92a["markActive"]
MARKS_7c85e8[["MARKS"]]
marksOf_6e58ff["marksOf"]
measurable_755652["measurable"]
metaRow_5d7e64["metaRow"]
meter_7edd4a[["meter"]]
midpoint_32db74["midpoint"]
missingElement_e9dc54["missingElement"]
mountCite_fa7d63["mountCite"]
mountCopyright_3c42b4["mountCopyright"]
mountHome_42af45["mountHome"]
mountMenu_77e4c6["mountMenu"]
mountOverlay_5d48cd["mountOverlay"]
n1038_d5b55f["hook mouseover"]
n1042_6e952d{"ternary"}
n1054_24c337["hook addEventListener"]
n1058_42443c{"if"}
n1091_d5b56b["hook mouseout"]
n1143_d5b5a5["hook focusin"]
n1155_3a4bae[["targetOf"]]
n1194_d5b5af["hook focusout"]
n1203_6f83af["open"]
n1207_3a4bb2[["loadRecords"]]
n1301_3b66d0["hook click"]
n1365_746769[["unsubscribe"]]
n1441_33e7a6[["dispose"]]
n1442_106743[["search"]]
n1577_6e9542[["remove"]]
n1666_5123f2[["load"]]
n2038_5d46c6[["overlay"]]
n217_6990b7["textContent"]
n2351_3a4c43[["loadGraph"]]
n2425_5d47d4["hook keydown"]
n2621_94bc2f["value"]
n3147_458209[["disarm"]]
n3383_67616c["lit"]
n3721_424572["hook scroll"]
n3787_424573["hook resize"]
n4620_676204["hook visibilitychange"]
n504_3be5d3[["onQuery"]]
n6407_145fe7[["detach"]]
n649_4f9ca1[["listener"]]
n687_557238["className"]
n7150_45843b[["panel"]]
n847_b886cf["nonce"]
node_22e09f[["node"]]
nodes_7ef49a[["nodes"]]
nonceOf_72d8b3["nonceOf"]
numberAt_35093e["numberAt"]
observeCounts_3c13e2["observeCounts"]
observer_5badff[["observer"]]
observeRail_63d4a9["observeRail"]
onSearchPage_1c4d08["onSearchPage"]
open_13f6d8["open"]
open_22e130[["open"]]
openButton_17f1f3[["openButton"]]
openSheet_5162db["openSheet"]
paceAt_1f3479["paceAt"]
pageFromPath_73300d["pageFromPath"]
pagePath_236be6["pagePath"]
pages_7f112a[["pages"]]
panelsOf_5bc5f6["panelsOf"]
parent_613c92[["parent"]]
pathOnly_afc730["pathOnly"]
pause_5afd29["pause"]
payloadOfHref_6026fe["payloadOfHref"]
payloadPath_16ef68["payloadPath"]
performance_77d011[["performance"]]
pixelsOfLength_7cf108["pixelsOfLength"]
placedOf_62bb5c["placedOf"]
placeStops_4e6d30["placeStops"]
plainMarkdown_c18cd0["plainMarkdown"]
play_5ec90d["play"]
principleOf_2b83ef["principleOf"]
progress_63b4fd["progress"]
queryPath_136232["queryPath"]
queryValue_2788ba["queryValue"]
rail_22e296[["rail"]]
railMeter_116d21["railMeter"]
reportFailure_5fe141["reportFailure"]
requestResults_484b7a["requestResults"]
response_32345c[["response"]]
reveal_1a0d43["reveal"]
root_22e2d2[["root"]]
routeMap_376555["routeMap"]
samplesOf_e17031["samplesOf"]
scroller_77110a["scroller"]
scrollToId_3aa3dd["scrollToId"]
sectionsOf_253fcc["sectionsOf"]
segmentsOf_42779e["segmentsOf"]
settle_269d67["settle"]
settleAfter_64e46e["settleAfter"]
shell_7f4b43[["shell"]]
shiftBlock_3502f1["shiftBlock"]
shortestOf_753f4b["shortestOf"]
showButtons_5884b1["showButtons"]
showField_535bfa["showField"]
sideFor_3fed89["sideFor"]
sizes_7f4c28[["sizes"]]
spansOf_2c2271["spansOf"]
specOf_3a45c5["specOf"]
style_7f522d[["style"]]
subscribeEvent_6a3796["subscribeEvent"]
tabFromPath_668596["tabFromPath"]
target_6a913c[["target"]]
teardown_7b66f2["teardown"]
TOOLTIPRELATIONS_51898b[["TOOLTIP_RELATIONS"]]
touchTargetOf_1d62db["touchTargetOf"]
travel_6bd7d7["travel"]
ts_27efcb["anatomy"]
viewOf_64e7af["viewOf"]
widestOf_780616["widestOf"]
window_721f3d[["window"]]
wire_7d3cba["wire"]
z_more["plus 150 more"]
aimOf_4be6db --> n1042_6e952d
anatomyRecord_724ae1 --> n1042_6e952d
anatomyRecord_724ae1 --> n1058_42443c
anatomyRecord_724ae1 --> n1155_3a4bae
anatomyRecord_724ae1 --> n1207_3a4bb2
appendChildren_7f34c9 -->|append| parent_613c92
applyAttributes_7c55d7 -->|setAttribute| element_52d001
attachHome_5fcce9 --> n1441_33e7a6
attachHome_5fcce9 --> observeCounts_3c13e2
attachHome_5fcce9 --> observeRail_63d4a9
attachLearningMap_25461e --> aimOf_4be6db
attachLearningMap_25461e --> cameraFit_239396
attachLearningMap_25461e -->|addEventListener| document_2367c9
attachLearningMap_25461e -->|removeEventListener| document_2367c9
attachLearningMap_25461e --> ease_35c89b
attachLearningMap_25461e --> framedOf_29a045
attachLearningMap_25461e -->|getPointAtLength| geometry_1cfe8f
attachLearningMap_25461e -->|getTotalLength| geometry_1cfe8f
attachLearningMap_25461e --> glideBack_2dd69c
attachLearningMap_25461e --> light_39cc87
attachLearningMap_25461e --> marksOf_6e58ff
attachLearningMap_25461e --> n1058_42443c
attachLearningMap_25461e -.->|writes| n3383_67616c
attachLearningMap_25461e ==>|visibilitychange| n4620_676204
attachLearningMap_25461e --> numberAt_35093e
attachLearningMap_25461e -->|disconnect| observer_5badff
attachLearningMap_25461e -->|observe| observer_5badff
attachLearningMap_25461e --> paceAt_1f3479
attachLearningMap_25461e --> pause_5afd29
attachLearningMap_25461e -->|now| performance_77d011
attachLearningMap_25461e --> play_5ec90d
attachLearningMap_25461e --> settle_269d67
attachLearningMap_25461e --> spansOf_2c2271
attachLearningMap_25461e --> touchTargetOf_1d62db
attachLearningMap_25461e --> widestOf_780616
attachPrerequisites_660330 --> hide_10fa9a
attachPrerequisites_660330 --> lightRequired_62cd83
attachPrerequisites_660330 ==>|addEventListener| n1054_24c337
attachPrerequisites_660330 --> n6407_145fe7
attachPrerequisites_660330 -->|addEventListener| target_6a913c
attachPrerequisites_660330 -->|removeEventListener| target_6a913c
attachSearchToggle_54e8cc -->|replaceChildren| bar_5663b1
attachSearchToggle_54e8cc --> cancel_484380
attachSearchToggle_54e8cc -->|addEventListener| closeButton_7f249e
attachSearchToggle_54e8cc --> createFilterBox_66b414
attachSearchToggle_54e8cc -->|addEventListener| field_7e6091
attachSearchToggle_54e8cc -->|focus| field_7e6091
attachSearchToggle_54e8cc --> iconButton_50185e
attachSearchToggle_54e8cc ==>|addEventListener| n1054_24c337
attachSearchToggle_54e8cc --> n1058_42443c
attachSearchToggle_54e8cc ==>|click| n1301_3b66d0
attachSearchToggle_54e8cc --> n1365_746769
attachSearchToggle_54e8cc -.->|writes| n2621_94bc2f
attachSearchToggle_54e8cc -->|addEventListener| openButton_17f1f3
attachSearchToggle_54e8cc --> queryValue_2788ba
attachSearchToggle_54e8cc --> requestResults_484b7a
attachSearchToggle_54e8cc --> showButtons_5884b1
attachSearchToggle_54e8cc --> showField_535bfa
attachSearchToggle_54e8cc --> subscribeEvent_6a3796
bindRail_30ee6d -->|addEventListener| main_22dfd8
bindRail_30ee6d -->|removeEventListener| main_22dfd8
bindRail_30ee6d -->|progress| meter_7edd4a
bindRail_30ee6d -->|refresh| meter_7edd4a
bindRail_30ee6d --> n1042_6e952d
bindRail_30ee6d --> n1058_42443c
bindRail_30ee6d ==>|scroll| n3721_424572
bindRail_30ee6d ==>|resize| n3787_424573
bindRail_30ee6d -->|disconnect| sizes_7f4c28
bindRail_30ee6d -->|observe| sizes_7f4c28
bindRail_30ee6d -->|addEventListener| window_721f3d
bindRail_30ee6d -->|removeEventListener| window_721f3d
bracketedAt_6343f3 --> n1042_6e952d
bracketedAt_6343f3 --> n1058_42443c
cameraFit_239396 --> n1042_6e952d
cameraFit_239396 --> n1058_42443c
cameraFit_239396 --> shortestOf_753f4b
cameraFit_239396 --> widestOf_780616
cancel_484380 --> n1058_42443c
cancel_484380 --> n3147_458209
cellOf_6d59ed --> n1058_42443c
centredTop_60d94d -->|getBoundingClientRect| main_22dfd8
centredTop_60d94d -->|getBoundingClientRect| target_6a913c
chapterOf_6db30a --> n1042_6e952d
chapterOf_6db30a --> n1058_42443c
chapterOf_6db30a --> plainMarkdown_c18cd0
chapterOf_6db30a --> principleOf_2b83ef
chapterOf_6db30a --> sectionsOf_253fcc
chunkKeyOf_748597 --> n1042_6e952d
chunkKeyOf_748597 --> n1058_42443c
citedPanelOf_313592 -->|getElementById| document_2367c9
citedPanelOf_313592 -->|getAttribute| link_22df6e
citedPanelOf_313592 --> n1042_6e952d
citedPanelOf_313592 -->|closest| node_22e09f
clearChildren_5ce3d4 -->|replaceChildren| parent_613c92
close_611acf -->|removeEventListener| document_2367c9
close_611acf -.->|remove| n1577_6e9542
close_611acf --> teardown_7b66f2
countUp_795530 --> easeOut_3f0cc5
countUp_795530 --> n1058_42443c
countUp_795530 -.->|writes| n217_6990b7
countUp_795530 -->|now| performance_77d011
createAnchorLink_55275a --> createElement_5ef66e
createAnchorLink_55275a -->|preventDefault| event_7e559a
createAnchorLink_55275a --> jumpTo_3fd97e
createAnchorLink_55275a -->|addEventListener| link_22df6e
createAnchorLink_55275a ==>|click| n1301_3b66d0
createAnchorLink_55275a --> specOf_3a45c5
createBackdrop_6b20f7 -->|addEventListener| backdrop_147b1f
createBackdrop_6b20f7 --> createElement_5ef66e
createBackdrop_6b20f7 --> emitEvent_539fa0
createBackdrop_6b20f7 --> n1058_42443c
createBackdrop_6b20f7 ==>|click| n1301_3b66d0
createChapterPanel_1dc11d --> labelledRow_5ca586
createChapterPanel_1dc11d --> metaRow_5d7e64
createChapterPanel_1dc11d --> n1042_6e952d
createCloseButton_515871 -->|addEventListener| button_41ff9c
createCloseButton_515871 --> createElement_5ef66e
createCloseButton_515871 --> emitEvent_539fa0
createCloseButton_515871 ==>|click| n1301_3b66d0
createDialog_3183a9 --> createCloseButton_515871
createDialog_3183a9 --> createElement_5ef66e
createElement_5ef66e --> appendChildren_7f34c9
createElement_5ef66e --> applyAttributes_7c55d7
createElement_5ef66e -->|createElement| document_2367c9
createElement_5ef66e --> n1058_42443c
createElement_5ef66e -.->|writes| n217_6990b7
createElement_5ef66e -.->|writes| n687_557238
createFilterBox_66b414 --> createElement_5ef66e
createFilterBox_66b414 -->|addEventListener| input_7e99c8
createFilterBox_66b414 ==>|addEventListener| n1054_24c337
createFilterBox_66b414 --> n504_3be5d3
createLink_7ca168 --> createAnchorLink_55275a
createLink_7ca168 --> n1058_42443c
createLink_7ca168 --> pageFromPath_73300d
declarationOf_3e2244 -->|get| declarations_1e73ce
declarationOf_3e2244 -->|set| declarations_1e73ce
declarationOf_3e2244 --> n1058_42443c
declarationOf_3e2244 -->|insertRule| open_22e130
declarationOf_3e2244 --> openSheet_5162db
declareStyle_6e01c9 --> declarationOf_3e2244
edgeNode_46861f --> createLink_7ca168
edgeNode_46861f --> n1042_6e952d
emitEvent_539fa0 -->|get| listeners_777c1d
emitEvent_539fa0 --> n649_4f9ca1
entryY_a5e721 --> n1042_6e952d
entryY_a5e721 --> n1058_42443c
expand_4c2cd1 -->|dispatchEvent| details_768a94
expand_4c2cd1 --> n1058_42443c
expand_4c2cd1 -.->|writes| n1203_6f83af
fetchPayload_3fae44 --> n1058_42443c
fetchPayload_3fae44 --> reportFailure_5fe141
fetchPayload_3fae44 -->|json| response_32345c
fragmentOf_70201e --> n1042_6e952d
framedOf_29a045 --> isGeometry_211381
framedOf_29a045 --> isRecord_722f49
framedOf_29a045 --> measurable_755652
framedOf_29a045 --> n1042_6e952d
framedOf_29a045 --> n1058_42443c
glideBack_2dd69c --> ease_35c89b
glideBack_2dd69c --> n1058_42443c
graphRelations_38d0d0 --> chunkKeyOf_748597
graphRelations_38d0d0 --> n1042_6e952d
graphRelations_38d0d0 --> n2351_3a4c43
graphRelations_38d0d0 -->|has| TOOLTIPRELATIONS_51898b
hide_10fa9a --> cancel_484380
hide_10fa9a --> clearChildren_5ce3d4
hide_10fa9a --> lightRequired_62cd83
hide_10fa9a -.->|remove| n1577_6e9542
iconButton_50185e --> createElement_5ef66e
isBox_323ab4 --> isRecord_722f49
isDashed_5a1718 --> isRecord_722f49
isGeometry_211381 --> isRecord_722f49
jumpTo_3fd97e --> scrollToId_3aa3dd
labelledRow_5ca586 --> createElement_5ef66e
layoutLearning_3b6601 --> cellOf_6d59ed
layoutLearning_3b6601 --> entryY_a5e721
layoutLearning_3b6601 --> placeStops_4e6d30
layoutLearning_3b6601 --> shiftBlock_3502f1
layoutLearning_3b6601 --> sideFor_3fed89
light_39cc87 --> n1058_42443c
light_39cc87 -.->|writes| n3383_67616c
lightRequired_62cd83 -->|get| nodes_7ef49a
listPages_264794 -->|all| pages_7f112a
loadContent_619503 --> anatomyRecord_724ae1
loadContent_619503 --> chapterOf_6db30a
loadContent_619503 --> fragmentOf_70201e
loadContent_619503 --> loadPayload_73f79d
loadContent_619503 --> loadReferences_70047d
loadContent_619503 --> n1042_6e952d
loadContent_619503 --> n1058_42443c
loadContent_619503 --> payloadOfHref_6026fe
loadPayload_73f79d --> fetchPayload_3fae44
loadPayload_73f79d -->|delete| held_22dd2c
loadPayload_73f79d -->|get| held_22dd2c
loadPayload_73f79d -->|set| held_22dd2c
loadPayload_73f79d --> n1058_42443c
loadReference_2c282c --> graphRelations_38d0d0
loadReference_2c282c --> loadContent_619503
loadReference_2c282c --> n1058_42443c
loadReferences_70047d -->|get| LOADERS_817ff1
loadReferences_70047d --> n1042_6e952d
loadReferences_70047d --> n1666_5123f2
markActive_23c92a -->|getAttribute| item_22ddf7
markActive_23c92a -->|setAttribute| item_22ddf7
markActive_23c92a --> n1042_6e952d
marksOf_6e58ff --> n1058_42443c
marksOf_6e58ff --> samplesOf_e17031
measurable_755652 --> isBox_323ab4
measurable_755652 --> isDashed_5a1718
metaRow_5d7e64 --> createElement_5ef66e
metaRow_5d7e64 --> edgeNode_46861f
metaRow_5d7e64 --> n1058_42443c
midpoint_32db74 -->|getBoundingClientRect| element_52d001
mountCite_fa7d63 --> citedPanelOf_313592
mountCite_fa7d63 -->|addEventListener| document_2367c9
mountCite_fa7d63 -->|removeEventListener| document_2367c9
mountCite_fa7d63 ==>|mouseover| n1038_d5b55f
mountCite_fa7d63 ==>|mouseout| n1091_d5b56b
mountCite_fa7d63 ==>|focusin| n1143_d5b5a5
mountCite_fa7d63 ==>|focusout| n1194_d5b5af
mountCite_fa7d63 -.->|remove| n1577_6e9542
mountCopyright_3c42b4 -->|replaceChildren| container_6778f7
mountCopyright_3c42b4 --> copyrightText_22cf41
mountCopyright_3c42b4 -.->|writes| n217_6990b7
mountHome_42af45 --> n1042_6e952d
mountHome_42af45 --> n1365_746769
mountHome_42af45 --> n1441_33e7a6
mountHome_42af45 --> subscribeEvent_6a3796
mountHome_42af45 --> wire_7d3cba
mountMenu_77e4c6 --> attachSearchToggle_54e8cc
mountMenu_77e4c6 -->|replaceChildren| container_6778f7
mountMenu_77e4c6 --> createElement_5ef66e
mountMenu_77e4c6 --> listPages_264794
mountMenu_77e4c6 --> markActive_23c92a
mountMenu_77e4c6 --> n1365_746769
mountMenu_77e4c6 -->|dispose| n1442_106743
mountMenu_77e4c6 -.->|dispose| n1442_106743
mountMenu_77e4c6 --> subscribeEvent_6a3796
mountOverlay_5d48cd --> close_611acf
mountOverlay_5d48cd --> n1058_42443c
mountOverlay_5d48cd --> n1441_33e7a6
mountOverlay_5d48cd --> open_13f6d8
mountOverlay_5d48cd --> subscribeEvent_6a3796
nonceOf_72d8b3 -->|querySelector| document_2367c9
nonceOf_72d8b3 --> n1042_6e952d
numberAt_35093e --> n1042_6e952d
observeCounts_3c13e2 --> countUp_795530
observeCounts_3c13e2 -->|unobserve| held_22dd2c
observeCounts_3c13e2 --> n1058_42443c
observeCounts_3c13e2 -->|disconnect| observer_5badff
observeCounts_3c13e2 -->|observe| observer_5badff
observeCounts_3c13e2 -->|querySelectorAll| root_22e2d2
observeRail_63d4a9 --> bindRail_30ee6d
observeRail_63d4a9 -->|getElementById| document_2367c9
observeRail_63d4a9 --> n1058_42443c
observeRail_63d4a9 --> railMeter_116d21
observeRail_63d4a9 -->|querySelector| root_22e2d2
observeRail_63d4a9 -->|querySelectorAll| root_22e2d2
onSearchPage_1c4d08 --> pageFromPath_73300d
open_13f6d8 --> createBackdrop_6b20f7
open_13f6d8 --> createDialog_3183a9
open_13f6d8 --> createElement_5ef66e
open_13f6d8 -->|addEventListener| document_2367c9
open_13f6d8 ==>|keydown| n2425_5d47d4
open_13f6d8 --> reveal_1a0d43
openSheet_5162db --> createElement_5ef66e
openSheet_5162db --> isStaticRender_22789d
openSheet_5162db --> n1058_42443c
openSheet_5162db -.->|writes| n847_b886cf
openSheet_5162db --> nonceOf_72d8b3
paceAt_1f3479 --> n1042_6e952d
pageFromPath_73300d --> segmentsOf_42779e
pagePath_236be6 --> n1042_6e952d
panelsOf_5bc5f6 --> createChapterPanel_1dc11d
panelsOf_5bc5f6 --> n1042_6e952d
pathOnly_afc730 --> n1042_6e952d
payloadOfHref_6026fe --> pageFromPath_73300d
payloadOfHref_6026fe --> payloadPath_16ef68
payloadOfHref_6026fe --> tabFromPath_668596
payloadPath_16ef68 --> n1042_6e952d
pixelsOfLength_7cf108 --> n1042_6e952d
pixelsOfLength_7cf108 --> n1058_42443c
placedOf_62bb5c --> n1042_6e952d
placedOf_62bb5c -->|querySelector| shell_7f4b43
placeStops_4e6d30 --> n1042_6e952d
plainMarkdown_c18cd0 --> bracketedAt_6343f3
plainMarkdown_c18cd0 -->|has| MARKS_7c85e8
plainMarkdown_c18cd0 --> n1042_6e952d
plainMarkdown_c18cd0 --> n1058_42443c
play_5ec90d --> n1058_42443c
play_5ec90d -->|now| performance_77d011
principleOf_2b83ef --> n1058_42443c
principleOf_2b83ef --> plainMarkdown_c18cd0
progress_63b4fd --> declareStyle_6e01c9
progress_63b4fd -->|getBoundingClientRect| main_22dfd8
progress_63b4fd --> n1058_42443c
progress_63b4fd -->|getBoundingClientRect| rail_22e296
queryPath_136232 --> pagePath_236be6
railMeter_116d21 -->|getBoundingClientRect| anchor_3f2242
railMeter_116d21 --> declareStyle_6e01c9
railMeter_116d21 -->|getBoundingClientRect| main_22dfd8
railMeter_116d21 --> midpoint_32db74
railMeter_116d21 --> n1058_42443c
railMeter_116d21 --> progress_63b4fd
railMeter_116d21 -->|getBoundingClientRect| rail_22e296
requestResults_484b7a --> emitEvent_539fa0
requestResults_484b7a --> n1058_42443c
requestResults_484b7a --> onSearchPage_1c4d08
requestResults_484b7a --> queryPath_136232
reveal_1a0d43 --> cancel_484380
reveal_1a0d43 --> clearChildren_5ce3d4
reveal_1a0d43 --> expand_4c2cd1
reveal_1a0d43 --> hide_10fa9a
reveal_1a0d43 --> loadReference_2c282c
reveal_1a0d43 --> n1058_42443c
reveal_1a0d43 -->|append| n7150_45843b
reveal_1a0d43 --> panelsOf_5bc5f6
reveal_1a0d43 -->|closest| target_6a913c
reveal_1a0d43 -->|querySelectorAll| target_6a913c
routeMap_376555 ==>|click| n1301_3b66d0
routeMap_376555 -->|addEventListener| shell_7f4b43
routeMap_376555 -->|removeEventListener| shell_7f4b43
samplesOf_e17031 -->|getPointAtLength| geometry_1cfe8f
scroller_77110a -->|getElementById| document_2367c9
scrollToId_3aa3dd -->|getElementById| document_2367c9
scrollToId_3aa3dd --> n1058_42443c
scrollToId_3aa3dd --> reveal_1a0d43
scrollToId_3aa3dd --> scroller_77110a
scrollToId_3aa3dd --> settleAfter_64e46e
scrollToId_3aa3dd --> travel_6bd7d7
sectionsOf_253fcc --> n1042_6e952d
sectionsOf_253fcc --> n1058_42443c
segmentsOf_42779e --> pathOnly_afc730
settle_269d67 --> cancel_484380
settle_269d67 --> glideBack_2dd69c
settle_269d67 --> n1058_42443c
settle_269d67 --> paceAt_1f3479
settleAfter_64e46e -->|addEventListener| main_22dfd8
settleAfter_64e46e -->|removeEventListener| main_22dfd8
settleAfter_64e46e ==>|addEventListener| n1054_24c337
settleAfter_64e46e --> n1058_42443c
settleAfter_64e46e --> travel_6bd7d7
settleAfter_64e46e -->|setTimeout| window_721f3d
shortestOf_753f4b --> n1042_6e952d
showButtons_5884b1 -->|replaceChildren| bar_5663b1
showButtons_5884b1 --> cancel_484380
showField_535bfa -->|replaceChildren| bar_5663b1
showField_535bfa -->|focus| field_7e6091
showField_535bfa -.->|writes| n2621_94bc2f
spansOf_2c2271 --> n1058_42443c
specOf_3a45c5 --> n1042_6e952d
subscribeEvent_6a3796 -->|add| existing_52546b
subscribeEvent_6a3796 -->|delete| existing_52546b
subscribeEvent_6a3796 --> isNamed_249cae
subscribeEvent_6a3796 -->|get| listeners_777c1d
subscribeEvent_6a3796 -->|set| listeners_777c1d
subscribeEvent_6a3796 --> n1058_42443c
subscribeEvent_6a3796 --> n649_4f9ca1
tabFromPath_668596 --> segmentsOf_42779e
teardown_7b66f2 -.->|remove| n1577_6e9542
teardown_7b66f2 -->|remove| n2038_5d46c6
teardown_7b66f2 -.->|remove| n2038_5d46c6
touchTargetOf_1d62db --> n1042_6e952d
touchTargetOf_1d62db --> pixelsOfLength_7cf108
touchTargetOf_1d62db -->|getPropertyValue| style_7f522d
travel_6bd7d7 --> centredTop_60d94d
travel_6bd7d7 -->|scrollTo| main_22dfd8
travel_6bd7d7 --> n1058_42443c
ts_27efcb -->|getElementById| document_2367c9
ts_27efcb --> missingElement_e9dc54
ts_27efcb --> mountCite_fa7d63
ts_27efcb --> mountCopyright_3c42b4
ts_27efcb --> mountHome_42af45
ts_27efcb --> mountMenu_77e4c6
ts_27efcb --> mountOverlay_5d48cd
ts_27efcb --> n1058_42443c
ts_27efcb --> n1441_33e7a6
viewOf_64e7af --> layoutLearning_3b6601
viewOf_64e7af --> n1042_6e952d
viewOf_64e7af --> n1058_42443c
viewOf_64e7af --> placedOf_62bb5c
viewOf_64e7af -->|querySelector| shell_7f4b43
wire_7d3cba --> attachHome_5fcce9
wire_7d3cba --> attachLearningMap_25461e
wire_7d3cba --> attachPrerequisites_660330
wire_7d3cba -->|querySelector| main_22dfd8
wire_7d3cba --> n1042_6e952d
wire_7d3cba --> n1058_42443c
wire_7d3cba --> n1441_33e7a6
wire_7d3cba --> routeMap_376555
wire_7d3cba --> viewOf_64e7af
classDef kCollab stroke:#7a5c1e,stroke-width:2px;
classDef kEntry stroke:#2f6f4f,stroke-width:2px;
classDef kGate stroke:#8a3324,stroke-width:2px;
classDef kHook stroke:#3a5a8a,stroke-width:2px;
classDef kMethod stroke:#555555,stroke-width:2px;
classDef kState stroke:#5a3a8a,stroke-width:2px;
class anchor_3f2242,backdrop_147b1f,bar_5663b1,button_41ff9c,closeButton_7f249e,container_6778f7,declarations_1e73ce,details_768a94,document_2367c9,element_52d001,event_7e559a,existing_52546b,field_7e6091,geometry_1cfe8f,held_22dd2c,input_7e99c8,item_22ddf7,link_22df6e,listeners_777c1d,LOADERS_817ff1,main_22dfd8,MARKS_7c85e8,meter_7edd4a,n1155_3a4bae,n1207_3a4bb2,n1365_746769,n1441_33e7a6,n1442_106743,n1577_6e9542,n1666_5123f2,n2038_5d46c6,n2351_3a4c43,n3147_458209,n504_3be5d3,n6407_145fe7,n649_4f9ca1,n7150_45843b,node_22e09f,nodes_7ef49a,observer_5badff,open_22e130,openButton_17f1f3,pages_7f112a,parent_613c92,performance_77d011,rail_22e296,response_32345c,root_22e2d2,shell_7f4b43,sizes_7f4c28,style_7f522d,target_6a913c,TOOLTIPRELATIONS_51898b,window_721f3d kCollab;
class ts_27efcb kEntry;
class n1042_6e952d,n1058_42443c kGate;
class n1038_d5b55f,n1054_24c337,n1091_d5b56b,n1143_d5b5a5,n1194_d5b5af,n1301_3b66d0,n2425_5d47d4,n3721_424572,n3787_424573,n4620_676204 kHook;
class aimOf_4be6db,anatomyRecord_724ae1,appendChildren_7f34c9,applyAttributes_7c55d7,attachHome_5fcce9,attachLearningMap_25461e,attachPrerequisites_660330,attachSearchToggle_54e8cc,bindRail_30ee6d,bracketedAt_6343f3,cameraFit_239396,cancel_484380,cellOf_6d59ed,centredTop_60d94d,chapterOf_6db30a,chunkKeyOf_748597,citedPanelOf_313592,clearChildren_5ce3d4,close_611acf,copyrightText_22cf41,countUp_795530,createAnchorLink_55275a,createBackdrop_6b20f7,createChapterPanel_1dc11d,createCloseButton_515871,createDialog_3183a9,createElement_5ef66e,createFilterBox_66b414,createLink_7ca168,declarationOf_3e2244,declareStyle_6e01c9,ease_35c89b,easeOut_3f0cc5,edgeNode_46861f,emitEvent_539fa0,entryY_a5e721,expand_4c2cd1,fetchPayload_3fae44,fragmentOf_70201e,framedOf_29a045,glideBack_2dd69c,graphRelations_38d0d0,hide_10fa9a,iconButton_50185e,isBox_323ab4,isDashed_5a1718,isGeometry_211381,isNamed_249cae,isRecord_722f49,isStaticRender_22789d,jumpTo_3fd97e,labelledRow_5ca586,layoutLearning_3b6601,light_39cc87,lightRequired_62cd83,listPages_264794,loadContent_619503,loadPayload_73f79d,loadReference_2c282c,loadReferences_70047d,markActive_23c92a,marksOf_6e58ff,measurable_755652,metaRow_5d7e64,midpoint_32db74,missingElement_e9dc54,mountCite_fa7d63,mountCopyright_3c42b4,mountHome_42af45,mountMenu_77e4c6,mountOverlay_5d48cd,nonceOf_72d8b3,numberAt_35093e,observeCounts_3c13e2,observeRail_63d4a9,onSearchPage_1c4d08,open_13f6d8,openSheet_5162db,paceAt_1f3479,pageFromPath_73300d,pagePath_236be6,panelsOf_5bc5f6,pathOnly_afc730,pause_5afd29,payloadOfHref_6026fe,payloadPath_16ef68,pixelsOfLength_7cf108,placedOf_62bb5c,placeStops_4e6d30,plainMarkdown_c18cd0,play_5ec90d,principleOf_2b83ef,progress_63b4fd,queryPath_136232,queryValue_2788ba,railMeter_116d21,reportFailure_5fe141,requestResults_484b7a,reveal_1a0d43,routeMap_376555,samplesOf_e17031,scroller_77110a,scrollToId_3aa3dd,sectionsOf_253fcc,segmentsOf_42779e,settle_269d67,settleAfter_64e46e,shiftBlock_3502f1,shortestOf_753f4b,showButtons_5884b1,showField_535bfa,sideFor_3fed89,spansOf_2c2271,specOf_3a45c5,subscribeEvent_6a3796,tabFromPath_668596,teardown_7b66f2,touchTargetOf_1d62db,travel_6bd7d7,viewOf_64e7af,widestOf_780616,wire_7d3cba kMethod;
class n1203_6f83af,n217_6990b7,n2621_94bc2f,n3383_67616c,n687_557238,n847_b886cf kState;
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
generated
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
generated
records: domain
renderers: product
styles: product
timers: runtime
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
applyHead_27955c["applyHead"]
attachLearningMap_25461e["attachLearningMap"]
attachSearchToggle_54e8cc["attachSearchToggle"]
countUp_795530["countUp"]
createElement_5ef66e["createElement"]
expand_4c2cd1["expand"]
flash_b5a2f4["flash"]
light_39cc87["light"]
mountCopyright_3c42b4["mountCopyright"]
n1203_6f83af["open"]
n217_6990b7["textContent"]
n2621_94bc2f["value"]
n3383_67616c["lit"]
n6499_494542["title"]
n687_557238["className"]
n847_b886cf["nonce"]
nodeText_782d80["nodeText"]
openSheet_5162db["openSheet"]
showField_535bfa["showField"]
applyHead_27955c -.->|writes| n217_6990b7
applyHead_27955c -.->|writes| n6499_494542
attachLearningMap_25461e -.->|writes| n3383_67616c
attachSearchToggle_54e8cc -.->|writes| n2621_94bc2f
countUp_795530 -.->|writes| n217_6990b7
createElement_5ef66e -.->|writes| n217_6990b7
createElement_5ef66e -.->|writes| n687_557238
expand_4c2cd1 -.->|writes| n1203_6f83af
flash_b5a2f4 -.->|writes| n687_557238
light_39cc87 -.->|writes| n3383_67616c
mountCopyright_3c42b4 -.->|writes| n217_6990b7
nodeText_782d80 -.->|writes| n217_6990b7
openSheet_5162db -.->|writes| n847_b886cf
showField_535bfa -.->|writes| n2621_94bc2f
classDef kCollab stroke:#7a5c1e,stroke-width:2px;
classDef kEntry stroke:#2f6f4f,stroke-width:2px;
classDef kGate stroke:#8a3324,stroke-width:2px;
classDef kHook stroke:#3a5a8a,stroke-width:2px;
classDef kMethod stroke:#555555,stroke-width:2px;
classDef kState stroke:#5a3a8a,stroke-width:2px;
class applyHead_27955c,attachLearningMap_25461e,attachSearchToggle_54e8cc,countUp_795530,createElement_5ef66e,expand_4c2cd1,flash_b5a2f4,light_39cc87,mountCopyright_3c42b4,nodeText_782d80,openSheet_5162db,showField_535bfa kMethod;
class n1203_6f83af,n217_6990b7,n2621_94bc2f,n3383_67616c,n6499_494542,n687_557238,n847_b886cf kState;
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

[Schema](26-Ontology.Schema) · [Build tree](28-Anatomy.Build-tree)

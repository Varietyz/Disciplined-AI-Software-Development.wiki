# Anatomy — Bane's Lab

> The Anatomy: the client source of this site, parsed on every build and published as the tree it is on disk, every folder and file with its stats, its syntax walk, its definitions and their call edges, and the diagnoses the parser ran.

Canonical: https://banes-lab.com/anatomy

# The Anatomy

The client source of this site, parsed on every build. This tab says what the page measures and how to read it. The tree tab is the source as it sits on disk: every folder and file, and for each file the syntax walk, the definitions with their call edges, and the source itself.

# Reading

## This page is derived

This tab is the one thing on the page I wrote; it says how to read the rest. Every panel, every number and the whole tree tab come out of the build: it parsed every source file of the site's client, built the call graph, ran the diagnoses and laid every syntax node on a grid. The page renders that output by shape, which is what [derived state](12-Methodology.Verify#derived-state) on the methodology page asks of any state. The module's totals are the measurements, and the edges between its containers are [A1·b the import graph](#this-page-is-derived-panel-b).

### What the reader is seeing

A page about a system is derived from the system in the same build that renders it, or it is a claim. A page that describes a codebase is prose about the codebase, and prose has no mechanism that makes it wrong when the codebase changes.

An architecture page names three containers and the tree holds four, the fourth added the week after the page was written, and every reader of the page reasons about a tree that no longer exists. A description written by hand is a second copy of the tree, and a second copy disagrees with the first from the day one of them moves.

Publish the derivation and not a description of it, so the page can only be as wrong as the build that produced it. Read every number on this page as a measurement taken at build time. Open the tree tab to see the source as it sits on disk; open a file to see its walk, its definitions and its source. Where a number here disagrees with the tree you can read, the tree is right and this page is stale.

Pick any file on the tree tab and open the same file on disk. The definitions, the line count and the imports on the page match the file, or the page was not derived from it.

The page describes the client source the reader is looking at and nothing behind it. The tooling that produced it, the documents that govern it and the checks that gate it are not on this tree, so they are not on this page.

The measurements are the same ones the quality tooling reads: how many definitions the parser found, how many call edges it resolved between them, how many calls it could not resolve, and the diagnoses it ran. A call the parser cannot resolve is counted and never guessed, so the resolution rate is a measured fraction and not a hope.

The import graph folds every import a file makes to the container that owns the imported file, so an edge is a container reaching into another container, counted. [The direction axis](15-Architecture.Model#the-direction-axis) on the architecture page says which way those edges may run; this graph says which way they do.

A1·a the measurements

Files 394
Lines of code 25021
Definitions 3634
Exported 2127
Callable 759
Call edges 1175
Unresolved calls 63
Resolution rate 0.95
Highest in-degree 188
Highest out-degree 19
isolated flow 2995
relay flow 258
entry flow 196
leaf flow 185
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
n_configuration -- 20 import(s) --> n_assets
n_configuration -- 140 import(s) --> n_core
n_configuration -- 28 import(s) --> n_domain
n_configuration -- 101 import(s) --> n_types
n_core -- 4 import(s) --> n_assets
n_core -- 27 import(s) --> n_configuration
n_core -- 36 import(s) --> n_types
n_domain -- 9 import(s) --> n_assets
n_domain -- 63 import(s) --> n_configuration
n_domain -- 27 import(s) --> n_core
n_domain -- 57 import(s) --> n_types
n_presentation -- 20 import(s) --> n_assets
n_presentation -- 187 import(s) --> n_configuration
n_presentation -- 122 import(s) --> n_core
n_presentation -- 21 import(s) --> n_domain
n_presentation -- 94 import(s) --> n_types
n_runtime -- 1 import(s) --> n_assets
n_runtime -- 5 import(s) --> n_core
n_runtime -- 1 import(s) --> n_domain
n_runtime -- 4 import(s) --> n_presentation
n_runtime -- 2 import(s) --> n_types
```

## The four parts, measured

[A system is a graph](15-Architecture.Model#a-system-is-a-graph) on the architecture page names four parts, and each one is measured here. The components are the definitions, the relations are the call edges between them, the schema is the set of diagnoses the parser can run, and the propagation is the fan-in every definition carries. The shape of the whole is [B1·a structure](#the-four-parts-measured-panel-a), and the order in which it runs is [B1·b logical flow](#the-four-parts-measured-panel-b).

### Components, relations, schema, propagation

Every definition carries an in-degree and an out-degree, and the two decide its flow class: an entry has callers and no callees, a leaf has callees and no callers, a relay has both, and an isolated definition has neither. The flow classes are counted per file, per folder and for the whole tree, so a container that is mostly leaves and a container that is mostly relays read differently before a single file is opened.

Definitions own what, code owns how is what the split between the two charts shows: the structure is what exists and how it is arranged, the logical flow is what calls what when it runs. Both are read from the same syntax trees, so they cannot disagree with each other, only with a tree that has moved since the build.

B1·a structure

```mermaid
flowchart LR
n_root["root · 394 files"]
n_configuration["configuration · 152 files"]
n_core["core · 75 files"]
n_domain["domain · 24 files"]
n_presentation["presentation · 109 files"]
n_runtime["runtime · 2 files"]
n_types["types · 25 files"]
n_root --> n_configuration
n_root --> n_core
n_root --> n_domain
n_root --> n_presentation
n_root --> n_runtime
n_root --> n_types
n_configuration_constants["constants · 28 files · infrastructure"]
n_configuration_icons["icons · 27 files · infrastructure"]
n_configuration_strings["strings · 97 files · product"]
n_configuration --> n_configuration_constants
n_configuration --> n_configuration_icons
n_configuration --> n_configuration_strings
n_core_analyzers["analyzers · 3 files · processing"]
n_core_assets["assets · 22 files · infrastructure"]
n_core_buses["buses · 1 files · infrastructure"]
n_core_converters["converters · 5 files · processing"]
n_core_factories["factories · 1 files · infrastructure"]
n_core_ids["ids · 31 files · infrastructure"]
n_core_loaders["loaders · 4 files · infrastructure"]
n_core_matchers["matchers · 1 files · processing"]
n_core_normalizers["normalizers · 2 files · processing"]
n_core_observers["observers · 4 files · application"]
n_core_predicates["predicates · 1 files · infrastructure"]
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
n_domain_converters["converters · 19 files · processing"]
n_domain_loaders["loaders · 3 files · infrastructure"]
n_domain_registries["registries · 2 files · infrastructure"]
n_domain --> n_domain_converters
n_domain --> n_domain_loaders
n_domain --> n_domain_registries
n_presentation_components["components · 15 files · product"]
n_presentation_effects["effects · 4 files · product"]
n_presentation_records["records · 12 files · domain"]
n_presentation_renderers["renderers · 29 files · product"]
n_presentation_styles["styles · 30 files · product"]
n_presentation_tokens["tokens · 4 files · product"]
n_presentation_views["views · 11 files · product"]
n_presentation_widgets["widgets · 4 files · product"]
n_presentation --> n_presentation_components
n_presentation --> n_presentation_effects
n_presentation --> n_presentation_records
n_presentation --> n_presentation_renderers
n_presentation --> n_presentation_styles
n_presentation --> n_presentation_tokens
n_presentation --> n_presentation_views
n_presentation --> n_presentation_widgets
n_runtime_coordinators["coordinators · 1 files · application"]
n_runtime_entrypoints["entrypoints · 1 files · runtime"]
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
anchoredOf_2dc32e["anchoredOf"]
anchorOf_7dc084["anchorOf"]
animate_131fde["animate"]
appendChildren_7f34c9["appendChildren"]
applyAttributes_7c55d7["applyAttributes"]
applyHead_406c13["applyHead"]
applyTag_72b952["applyTag"]
armLink_352fba["armLink"]
arrow_7e0b3d[["arrow"]]
backdrop_147b1f[["backdrop"]]
breadcrumb_105216["breadcrumb"]
button_41ff9c[["button"]]
cancel_332353["cancel"]
centredTop_297102["centredTop"]
chapterOf_561e70["chapterOf"]
clampedTop_20c7a8["clampedTop"]
clearChildren_5ce3d4["clearChildren"]
close_611acf["close"]
container_6778f7[["container"]]
convertMarkup_359f23["convertMarkup"]
createAnchorLink_2f2e90["createAnchorLink"]
createBackdrop_6b20f7["createBackdrop"]
createChapterPanel_6e9a68["createChapterPanel"]
createCloseButton_515871["createCloseButton"]
createDialog_3183a9["createDialog"]
createElement_5ef66e["createElement"]
createExternalLink_3273e1["createExternalLink"]
createLink_14ac37["createLink"]
createPageLink_313693["createPageLink"]
createRecordPanel_405d5f["createRecordPanel"]
createVectorElement_cd7c5a["createVectorElement"]
crumbsOf_605e0d["crumbsOf"]
cutAtWord_5a8b9d["cutAtWord"]
details_768a94[["details"]]
dial_22db0a[["dial"]]
document_2367c9[["document"]]
edgeNode_5de4c3["edgeNode"]
element_52d001[["element"]]
emitEvent_539fa0["emitEvent"]
event_7e559a[["event"]]
existing_52546b[["existing"]]
expand_6da304["expand"]
fetchPayload_ea75f0["fetchPayload"]
fill_f51882["fill"]
fragmentOf_255e12["fragmentOf"]
headOf_5e8148["headOf"]
held_22dd2c[["held"]]
hide_1f65a7["hide"]
hrefOf_1d9a0c["hrefOf"]
isInside_463a1d["isInside"]
isNamed_249cae["isNamed"]
isNodeFragment_4d1f91["isNodeFragment"]
item_22ddf7[["item"]]
jumpTo_7fd2cd["jumpTo"]
KINDBYTAG_3cfcf5[["KIND_BY_TAG"]]
labelledRow_775517["labelledRow"]
link_22df6e[["link"]]
linkEnd_43049b["linkEnd"]
linkOf_5ffe0b["linkOf"]
listeners_777c1d[["listeners"]]
listPages_264794["listPages"]
loadContent_f33e5f["loadContent"]
LOADERS_817ff1[["LOADERS"]]
loadPayload_653f57["loadPayload"]
loadReference_513437["loadReference"]
loadReferences_77d4fb["loadReferences"]
main_22dfd8[["main"]]
markActive_747038["markActive"]
MARKS_7c85e8[["MARKS"]]
metaRow_165a30["metaRow"]
mountMenu_e8e5be["mountMenu"]
mountOverlay_5d48cd["mountOverlay"]
mountReference_5c8dd3["mountReference"]
mutations_20c39d[["mutations"]]
n1052_6f83a7{"if"}
n1056_33e795[["dispose"]]
n1063_70d0eb{"ternary"}
n1078_3a4baa[["anatomyReference"]]
n1098_6f83a8["open"]
n1244_229e8d[["load"]]
n1350_10673f[["unsubscribe"]]
n1387_746769["hook popstate"]
n1399_5d3ed8["hook click"]
n1532_6e9542[["remove"]]
n1684_3a4bc4[["withEvidence"]]
n1795_6e954b["hook addEventListener"]
n2032_5661b8["left"]
n2038_5d46c6[["overlay"]]
n2077_5661b8["top"]
n2389_6e95c6[["track"]]
n2425_5d47d4["hook keydown"]
n2977_45819f[["disarm"]]
n3841_6e9668[["trackTree"]]
n5380_4944b1["title"]
n5797_4944c2["textContent"]
n5946_458344["hook mouseover"]
n5999_458345["hook mouseout"]
n6051_4583aa["hook focusin"]
n6102_4583ae["hook focusout"]
n6203_4583b2["hook pointerdown"]
n649_4f9ca1[["listener"]]
n650_33ff58{"guard"}
n650_33ff58_fail["throw"]
n6772_4583c8[["panel"]]
n752_7ee755["className"]
navigate_1ed1cd["navigate"]
node_22e09f[["node"]]
observeAnimations_62b7da["observeAnimations"]
observer_5badff[["observer"]]
onMutate_c51030["onMutate"]
ontologyTarget_78da62["ontologyTarget"]
open_13f6d8["open"]
pageFromPath_73300d["pageFromPath"]
pageHead_6b46b8["pageHead"]
pagePath_236be6["pagePath"]
pages_7f112a[["pages"]]
panelsOf_304373["panelsOf"]
parent_613c92[["parent"]]
pathOnly_afc730["pathOnly"]
payloadOfHref_7be11f["payloadOfHref"]
payloadPath_593ebc["payloadPath"]
placePanel_107975["placePanel"]
plainMarkdown_674887["plainMarkdown"]
plainText_28db10["plainText"]
primeReplay_3152d5["primeReplay"]
principleOf_30f5db["principleOf"]
QUOTES_180001[["QUOTES"]]
refOfAnchor_a2a52a["refOfAnchor"]
relatedOf_5cfb98["relatedOf"]
render_49bf68["render"]
replay_31a953["replay"]
required_12bbba["required"]
response_32345c[["response"]]
reveal_567aea["reveal"]
root_22e2d2[["root"]]
scan_186907["scan"]
schemaOf_2a5508["schemaOf"]
scroller_54f5cd["scroller"]
scrollToId_24c56c["scrollToId"]
secondaryTab_2ffe9a["secondaryTab"]
sectionsOf_1b17f1["sectionsOf"]
segmentsOf_42779e["segmentsOf"]
settle_7bfd98["settle"]
settleAfter_1337f6["settleAfter"]
show_576c1f["show"]
specOf_45eece["specOf"]
staggerDelay_66acbb["staggerDelay"]
start_1f92df["start"]
startRouting_3aa186["startRouting"]
subscribeEvent_6a3796["subscribeEvent"]
summarizeMarkup_389549["summarizeMarkup"]
summaryRow_3837aa["summaryRow"]
TABBYFACE_3fb345[["TAB_BY_FACE"]]
tabFromPath_668596["tabFromPath"]
tabHead_7ff612["tabHead"]
tabLink_1369ee["tabLink"]
tabPath_35c8ab["tabPath"]
target_6a913c[["target"]]
targetOfHref_6f744f["targetOfHref"]
teardown_7b66f2["teardown"]
titleRow_6135bd["titleRow"]
trackElement_30afd1["trackElement"]
travel_33a6f3["travel"]
TRIGGEREVENTS_5248d6[["TRIGGER_EVENTS"]]
ts_27efcb["anatomy"]
webPage_382ec9["webPage"]
window_721f3d[["window"]]
z_more["plus 16 more"]
anchoredOf_2dc32e -->|getAttribute| anchor_3f2242
anchoredOf_2dc32e --> linkOf_5ffe0b
anchoredOf_2dc32e --> n1063_70d0eb
anchoredOf_2dc32e --> targetOfHref_6f744f
anchorOf_7dc084 --> n1063_70d0eb
animate_131fde -->|getAttribute| element_52d001
animate_131fde --> n1052_6f83a7
animate_131fde --> staggerDelay_66acbb
appendChildren_7f34c9 -->|append| parent_613c92
applyAttributes_7c55d7 -->|setAttribute| element_52d001
applyHead_406c13 --> fill_f51882
applyHead_406c13 --> n1052_6f83a7
applyHead_406c13 -.->|writes| n5380_4944b1
applyHead_406c13 -.->|writes| n5797_4944c2
applyHead_406c13 -->|querySelector| root_22e2d2
applyTag_72b952 --> hrefOf_1d9a0c
applyTag_72b952 -->|get| KINDBYTAG_3cfcf5
applyTag_72b952 --> n1052_6f83a7
applyTag_72b952 --> n1063_70d0eb
armLink_352fba -->|append| anchor_3f2242
armLink_352fba -->|remove| arrow_7e0b3d
armLink_352fba -.->|remove| arrow_7e0b3d
armLink_352fba --> createElement_5ef66e
armLink_352fba --> createVectorElement_cd7c5a
armLink_352fba -->|remove| dial_22db0a
armLink_352fba -.->|remove| dial_22db0a
armLink_352fba -.->|remove| n1532_6e9542
cancel_332353 --> n1052_6f83a7
cancel_332353 --> n2977_45819f
centredTop_297102 -->|getBoundingClientRect| main_22dfd8
centredTop_297102 -->|getBoundingClientRect| target_6a913c
chapterOf_561e70 --> n1052_6f83a7
chapterOf_561e70 --> n1063_70d0eb
chapterOf_561e70 --> plainMarkdown_674887
chapterOf_561e70 --> principleOf_30f5db
chapterOf_561e70 --> sectionsOf_1b17f1
clearChildren_5ce3d4 -->|replaceChildren| parent_613c92
close_611acf -->|removeEventListener| document_2367c9
close_611acf -.->|remove| n1532_6e9542
close_611acf --> teardown_7b66f2
convertMarkup_359f23 --> applyTag_72b952
convertMarkup_359f23 --> n1052_6f83a7
convertMarkup_359f23 --> n1063_70d0eb
createAnchorLink_2f2e90 --> createElement_5ef66e
createAnchorLink_2f2e90 -->|preventDefault| event_7e559a
createAnchorLink_2f2e90 --> jumpTo_7fd2cd
createAnchorLink_2f2e90 -->|addEventListener| link_22df6e
createAnchorLink_2f2e90 ==>|click| n1399_5d3ed8
createAnchorLink_2f2e90 --> specOf_45eece
createBackdrop_6b20f7 -->|addEventListener| backdrop_147b1f
createBackdrop_6b20f7 --> createElement_5ef66e
createBackdrop_6b20f7 --> emitEvent_539fa0
createBackdrop_6b20f7 --> n1052_6f83a7
createBackdrop_6b20f7 ==>|click| n1399_5d3ed8
createChapterPanel_6e9a68 --> labelledRow_775517
createChapterPanel_6e9a68 --> metaRow_165a30
createChapterPanel_6e9a68 --> n1063_70d0eb
createChapterPanel_6e9a68 --> summaryRow_3837aa
createChapterPanel_6e9a68 --> titleRow_6135bd
createCloseButton_515871 -->|addEventListener| button_41ff9c
createCloseButton_515871 --> createElement_5ef66e
createCloseButton_515871 --> emitEvent_539fa0
createCloseButton_515871 ==>|click| n1399_5d3ed8
createDialog_3183a9 --> createCloseButton_515871
createDialog_3183a9 --> createElement_5ef66e
createElement_5ef66e --> appendChildren_7f34c9
createElement_5ef66e --> applyAttributes_7c55d7
createElement_5ef66e -->|createElement| document_2367c9
createElement_5ef66e --> n1052_6f83a7
createElement_5ef66e -.->|writes| n5797_4944c2
createElement_5ef66e -.->|writes| n752_7ee755
createExternalLink_3273e1 --> createElement_5ef66e
createExternalLink_3273e1 --> specOf_45eece
createLink_14ac37 --> createAnchorLink_2f2e90
createLink_14ac37 --> createExternalLink_3273e1
createLink_14ac37 --> createPageLink_313693
createLink_14ac37 --> n1052_6f83a7
createLink_14ac37 --> pageFromPath_73300d
createPageLink_313693 --> anchorOf_7dc084
createPageLink_313693 --> createElement_5ef66e
createPageLink_313693 --> emitEvent_539fa0
createPageLink_313693 -->|preventDefault| event_7e559a
createPageLink_313693 --> jumpTo_7fd2cd
createPageLink_313693 -->|addEventListener| link_22df6e
createPageLink_313693 --> n1052_6f83a7
createPageLink_313693 ==>|click| n1399_5d3ed8
createPageLink_313693 --> specOf_45eece
createRecordPanel_405d5f --> metaRow_165a30
createRecordPanel_405d5f --> summaryRow_3837aa
createRecordPanel_405d5f --> titleRow_6135bd
createVectorElement_cd7c5a -->|importNode| document_2367c9
crumbsOf_605e0d --> n1052_6f83a7
crumbsOf_605e0d --> n1063_70d0eb
crumbsOf_605e0d --> pagePath_236be6
cutAtWord_5a8b9d --> n1052_6f83a7
cutAtWord_5a8b9d --> n1063_70d0eb
edgeNode_5de4c3 --> createLink_14ac37
edgeNode_5de4c3 --> hrefOf_1d9a0c
edgeNode_5de4c3 --> n1063_70d0eb
emitEvent_539fa0 -->|get| listeners_777c1d
emitEvent_539fa0 --> n649_4f9ca1
expand_6da304 -->|dispatchEvent| details_768a94
expand_6da304 --> n1052_6f83a7
expand_6da304 -.->|writes| n1098_6f83a8
fetchPayload_ea75f0 --> n1052_6f83a7
fetchPayload_ea75f0 -->|json| response_32345c
fill_f51882 -->|querySelector| root_22e2d2
fragmentOf_255e12 --> n1063_70d0eb
headOf_5e8148 --> n1052_6f83a7
headOf_5e8148 --> n1063_70d0eb
headOf_5e8148 --> pageHead_6b46b8
headOf_5e8148 --> pagePath_236be6
headOf_5e8148 --> schemaOf_2a5508
headOf_5e8148 --> secondaryTab_2ffe9a
headOf_5e8148 --> tabHead_7ff612
hide_1f65a7 --> cancel_332353
hide_1f65a7 --> clearChildren_5ce3d4
hide_1f65a7 -.->|remove| n1532_6e9542
hrefOf_1d9a0c --> n1052_6f83a7
hrefOf_1d9a0c --> n1063_70d0eb
hrefOf_1d9a0c -->|has| QUOTES_180001
hrefOf_1d9a0c -->|get| TABBYFACE_3fb345
hrefOf_1d9a0c --> tabPath_35c8ab
isInside_463a1d -->|contains| container_6778f7
jumpTo_7fd2cd --> scrollToId_24c56c
labelledRow_775517 --> createElement_5ef66e
linkEnd_43049b --> n1063_70d0eb
linkOf_5ffe0b --> n1063_70d0eb
linkOf_5ffe0b -->|closest| node_22e09f
listPages_264794 -->|all| pages_7f112a
loadContent_f33e5f --> chapterOf_561e70
loadContent_f33e5f --> fragmentOf_255e12
loadContent_f33e5f --> loadPayload_653f57
loadContent_f33e5f --> loadReferences_77d4fb
loadContent_f33e5f --> n1052_6f83a7
loadContent_f33e5f --> n1063_70d0eb
loadContent_f33e5f --> n1078_3a4baa
loadContent_f33e5f --> payloadOfHref_7be11f
loadPayload_653f57 --> fetchPayload_ea75f0
loadPayload_653f57 -->|delete| held_22dd2c
loadPayload_653f57 -->|get| held_22dd2c
loadPayload_653f57 -->|set| held_22dd2c
loadPayload_653f57 --> n1052_6f83a7
loadReference_513437 --> loadContent_f33e5f
loadReference_513437 --> n1052_6f83a7
loadReference_513437 --> n1684_3a4bc4
loadReferences_77d4fb -->|get| LOADERS_817ff1
loadReferences_77d4fb --> n1063_70d0eb
loadReferences_77d4fb --> n1244_229e8d
markActive_747038 -->|querySelectorAll| container_6778f7
markActive_747038 -->|getAttribute| item_22ddf7
markActive_747038 -->|setAttribute| item_22ddf7
markActive_747038 --> n1063_70d0eb
metaRow_165a30 --> createElement_5ef66e
metaRow_165a30 --> edgeNode_5de4c3
metaRow_165a30 --> n1052_6f83a7
mountMenu_e8e5be -->|replaceChildren| container_6778f7
mountMenu_e8e5be --> createElement_5ef66e
mountMenu_e8e5be --> listPages_264794
mountMenu_e8e5be --> markActive_747038
mountMenu_e8e5be --> n1350_10673f
mountMenu_e8e5be --> subscribeEvent_6a3796
mountOverlay_5d48cd --> close_611acf
mountOverlay_5d48cd --> n1052_6f83a7
mountOverlay_5d48cd --> n1056_33e795
mountOverlay_5d48cd --> open_13f6d8
mountOverlay_5d48cd --> subscribeEvent_6a3796
mountReference_5c8dd3 --> anchoredOf_2dc32e
mountReference_5c8dd3 --> armLink_352fba
mountReference_5c8dd3 --> cancel_332353
mountReference_5c8dd3 --> clearChildren_5ce3d4
mountReference_5c8dd3 --> createElement_5ef66e
mountReference_5c8dd3 -->|addEventListener| document_2367c9
mountReference_5c8dd3 -->|removeEventListener| document_2367c9
mountReference_5c8dd3 -->|preventDefault| event_7e559a
mountReference_5c8dd3 -->|stopImmediatePropagation| event_7e559a
mountReference_5c8dd3 --> hide_1f65a7
mountReference_5c8dd3 --> isInside_463a1d
mountReference_5c8dd3 --> linkOf_5ffe0b
mountReference_5c8dd3 --> loadReference_513437
mountReference_5c8dd3 --> n1052_6f83a7
mountReference_5c8dd3 --> n1063_70d0eb
mountReference_5c8dd3 ==>|click| n1399_5d3ed8
mountReference_5c8dd3 -.->|remove| n1532_6e9542
mountReference_5c8dd3 ==>|keydown| n2425_5d47d4
mountReference_5c8dd3 --> n2977_45819f
mountReference_5c8dd3 ==>|mouseover| n5946_458344
mountReference_5c8dd3 ==>|mouseout| n5999_458345
mountReference_5c8dd3 ==>|focusin| n6051_4583aa
mountReference_5c8dd3 ==>|focusout| n6102_4583ae
mountReference_5c8dd3 ==>|pointerdown| n6203_4583b2
mountReference_5c8dd3 -->|append| n6772_4583c8
mountReference_5c8dd3 -->|remove| n6772_4583c8
mountReference_5c8dd3 -.->|remove| n6772_4583c8
mountReference_5c8dd3 --> panelsOf_304373
mountReference_5c8dd3 --> placePanel_107975
mountReference_5c8dd3 --> relatedOf_5cfb98
mountReference_5c8dd3 --> reveal_567aea
mountReference_5c8dd3 --> settle_7bfd98
mountReference_5c8dd3 --> show_576c1f
n650_33ff58 -->|fail| n650_33ff58_fail
navigate_1ed1cd --> n1052_6f83a7
navigate_1ed1cd --> render_49bf68
observeAnimations_62b7da -->|disconnect| mutations_20c39d
observeAnimations_62b7da --> n3841_6e9668
observeAnimations_62b7da -->|disconnect| observer_5badff
observeAnimations_62b7da --> onMutate_c51030
observeAnimations_62b7da --> scan_186907
onMutate_c51030 --> n1052_6f83a7
onMutate_c51030 -->|hasAttribute| node_22e09f
onMutate_c51030 --> scan_186907
onMutate_c51030 --> trackElement_30afd1
ontologyTarget_78da62 --> n1063_70d0eb
ontologyTarget_78da62 --> refOfAnchor_a2a52a
open_13f6d8 --> createBackdrop_6b20f7
open_13f6d8 --> createDialog_3183a9
open_13f6d8 --> createElement_5ef66e
open_13f6d8 -->|addEventListener| document_2367c9
open_13f6d8 ==>|keydown| n2425_5d47d4
open_13f6d8 --> reveal_567aea
pageFromPath_73300d --> segmentsOf_42779e
pageHead_6b46b8 --> n1063_70d0eb
pageHead_6b46b8 --> pagePath_236be6
pageHead_6b46b8 --> schemaOf_2a5508
pagePath_236be6 --> n1063_70d0eb
panelsOf_304373 --> createChapterPanel_6e9a68
panelsOf_304373 --> createRecordPanel_405d5f
panelsOf_304373 --> n1063_70d0eb
pathOnly_afc730 --> n1063_70d0eb
payloadOfHref_7be11f --> pageFromPath_73300d
payloadOfHref_7be11f --> payloadPath_593ebc
payloadOfHref_7be11f --> tabFromPath_668596
payloadPath_593ebc --> n1063_70d0eb
placePanel_107975 -->|getBoundingClientRect| anchor_3f2242
placePanel_107975 --> clampedTop_20c7a8
placePanel_107975 --> n1063_70d0eb
placePanel_107975 -.->|writes| n2032_5661b8
placePanel_107975 -.->|writes| n2077_5661b8
plainMarkdown_674887 --> linkEnd_43049b
plainMarkdown_674887 -->|has| MARKS_7c85e8
plainMarkdown_674887 --> n1052_6f83a7
plainMarkdown_674887 --> n1063_70d0eb
plainText_28db10 --> convertMarkup_359f23
primeReplay_3152d5 -->|addEventListener| element_52d001
primeReplay_3152d5 ==>|addEventListener| n1795_6e954b
primeReplay_3152d5 --> replay_31a953
principleOf_30f5db --> n1052_6f83a7
principleOf_30f5db --> plainMarkdown_674887
refOfAnchor_a2a52a --> n1052_6f83a7
relatedOf_5cfb98 --> n1063_70d0eb
render_49bf68 --> applyHead_406c13
render_49bf68 --> emitEvent_539fa0
render_49bf68 --> headOf_5e8148
render_49bf68 -->|replaceChildren| main_22dfd8
render_49bf68 -->|scrollTo| main_22dfd8
render_49bf68 --> n1052_6f83a7
replay_31a953 -->|getBoundingClientRect| element_52d001
replay_31a953 -.->|remove| n1532_6e9542
required_12bbba -->|getElementById| document_2367c9
required_12bbba --> n1052_6f83a7
required_12bbba --> n650_33ff58
reveal_567aea --> cancel_332353
reveal_567aea --> clearChildren_5ce3d4
reveal_567aea --> expand_6da304
reveal_567aea --> hide_1f65a7
reveal_567aea --> loadReference_513437
reveal_567aea --> n1052_6f83a7
reveal_567aea -->|append| n6772_4583c8
reveal_567aea --> panelsOf_304373
reveal_567aea --> placePanel_107975
reveal_567aea -->|closest| target_6a913c
reveal_567aea -->|querySelectorAll| target_6a913c
scan_186907 -->|querySelectorAll| root_22e2d2
scan_186907 --> trackElement_30afd1
schemaOf_2a5508 --> webPage_382ec9
scroller_54f5cd -->|getElementById| document_2367c9
scrollToId_24c56c -->|getElementById| document_2367c9
scrollToId_24c56c --> n1052_6f83a7
scrollToId_24c56c --> reveal_567aea
scrollToId_24c56c --> scroller_54f5cd
scrollToId_24c56c --> settleAfter_1337f6
scrollToId_24c56c --> travel_33a6f3
secondaryTab_2ffe9a --> n1052_6f83a7
secondaryTab_2ffe9a --> tabFromPath_668596
sectionsOf_1b17f1 --> n1052_6f83a7
segmentsOf_42779e --> pathOnly_afc730
settle_7bfd98 --> cancel_332353
settleAfter_1337f6 -->|addEventListener| main_22dfd8
settleAfter_1337f6 -->|removeEventListener| main_22dfd8
settleAfter_1337f6 --> n1052_6f83a7
settleAfter_1337f6 ==>|addEventListener| n1795_6e954b
settleAfter_1337f6 --> travel_33a6f3
settleAfter_1337f6 -->|setTimeout| window_721f3d
show_576c1f --> armLink_352fba
show_576c1f --> cancel_332353
show_576c1f --> isInside_463a1d
show_576c1f --> n1052_6f83a7
show_576c1f --> n1063_70d0eb
show_576c1f --> reveal_567aea
specOf_45eece --> n1063_70d0eb
staggerDelay_66acbb -->|closest| element_52d001
staggerDelay_66acbb --> n1052_6f83a7
staggerDelay_66acbb --> n1063_70d0eb
staggerDelay_66acbb -->|getAttribute| parent_613c92
staggerDelay_66acbb -->|querySelectorAll| parent_613c92
start_1f92df --> mountMenu_e8e5be
start_1f92df --> mountOverlay_5d48cd
start_1f92df --> mountReference_5c8dd3
start_1f92df --> n1056_33e795
start_1f92df --> observeAnimations_62b7da
start_1f92df --> required_12bbba
start_1f92df --> startRouting_3aa186
startRouting_3aa186 --> n1350_10673f
startRouting_3aa186 ==>|popstate| n1387_746769
startRouting_3aa186 --> navigate_1ed1cd
startRouting_3aa186 --> pageFromPath_73300d
startRouting_3aa186 --> pagePath_236be6
startRouting_3aa186 --> render_49bf68
startRouting_3aa186 --> subscribeEvent_6a3796
startRouting_3aa186 -->|addEventListener| window_721f3d
startRouting_3aa186 -->|removeEventListener| window_721f3d
subscribeEvent_6a3796 -->|add| existing_52546b
subscribeEvent_6a3796 -->|delete| existing_52546b
subscribeEvent_6a3796 --> isNamed_249cae
subscribeEvent_6a3796 -->|get| listeners_777c1d
subscribeEvent_6a3796 -->|set| listeners_777c1d
subscribeEvent_6a3796 --> n1052_6f83a7
subscribeEvent_6a3796 --> n649_4f9ca1
summarizeMarkup_389549 --> cutAtWord_5a8b9d
summarizeMarkup_389549 --> n1063_70d0eb
summarizeMarkup_389549 --> plainText_28db10
summaryRow_3837aa --> createElement_5ef66e
summaryRow_3837aa --> n1063_70d0eb
tabFromPath_668596 --> segmentsOf_42779e
tabHead_7ff612 --> schemaOf_2a5508
tabHead_7ff612 --> summarizeMarkup_389549
tabHead_7ff612 --> tabLink_1369ee
tabLink_1369ee --> n1063_70d0eb
tabLink_1369ee --> pagePath_236be6
tabPath_35c8ab --> n1063_70d0eb
tabPath_35c8ab --> pagePath_236be6
tabPath_35c8ab --> tabLink_1369ee
targetOfHref_6f744f --> fragmentOf_255e12
targetOfHref_6f744f --> isNodeFragment_4d1f91
targetOfHref_6f744f --> n1052_6f83a7
targetOfHref_6f744f --> ontologyTarget_78da62
targetOfHref_6f744f --> pageFromPath_73300d
teardown_7b66f2 -.->|remove| n1532_6e9542
teardown_7b66f2 -->|remove| n2038_5d46c6
teardown_7b66f2 -.->|remove| n2038_5d46c6
titleRow_6135bd --> createElement_5ef66e
titleRow_6135bd --> n1052_6f83a7
trackElement_30afd1 --> animate_131fde
trackElement_30afd1 -->|getAttribute| element_52d001
trackElement_30afd1 --> n1052_6f83a7
trackElement_30afd1 --> n2389_6e95c6
trackElement_30afd1 --> primeReplay_3152d5
trackElement_30afd1 -->|get| TRIGGEREVENTS_5248d6
travel_33a6f3 --> centredTop_297102
travel_33a6f3 -->|scrollTo| main_22dfd8
travel_33a6f3 --> n1052_6f83a7
ts_27efcb -->|getElementById| document_2367c9
ts_27efcb --> mountMenu_e8e5be
ts_27efcb --> mountOverlay_5d48cd
ts_27efcb --> mountReference_5c8dd3
ts_27efcb --> n1052_6f83a7
ts_27efcb --> n1056_33e795
ts_27efcb --> n650_33ff58
ts_27efcb --> observeAnimations_62b7da
ts_27efcb --> required_12bbba
ts_27efcb --> start_1f92df
ts_27efcb --> startRouting_3aa186
webPage_382ec9 --> breadcrumb_105216
webPage_382ec9 --> crumbsOf_605e0d
webPage_382ec9 --> n1052_6f83a7
classDef kCollab stroke:#7a5c1e,stroke-width:2px;
classDef kEntry stroke:#2f6f4f,stroke-width:2px;
classDef kGate stroke:#8a3324,stroke-width:2px;
classDef kHook stroke:#3a5a8a,stroke-width:2px;
classDef kMethod stroke:#555555,stroke-width:2px;
classDef kState stroke:#5a3a8a,stroke-width:2px;
class anchor_3f2242,arrow_7e0b3d,backdrop_147b1f,button_41ff9c,container_6778f7,details_768a94,dial_22db0a,document_2367c9,element_52d001,event_7e559a,existing_52546b,held_22dd2c,item_22ddf7,KINDBYTAG_3cfcf5,link_22df6e,listeners_777c1d,LOADERS_817ff1,main_22dfd8,MARKS_7c85e8,mutations_20c39d,n1056_33e795,n1078_3a4baa,n1244_229e8d,n1350_10673f,n1532_6e9542,n1684_3a4bc4,n2038_5d46c6,n2389_6e95c6,n2977_45819f,n3841_6e9668,n649_4f9ca1,n6772_4583c8,node_22e09f,observer_5badff,pages_7f112a,parent_613c92,QUOTES_180001,response_32345c,root_22e2d2,TABBYFACE_3fb345,target_6a913c,TRIGGEREVENTS_5248d6,window_721f3d kCollab;
class ts_27efcb kEntry;
class n1052_6f83a7,n1063_70d0eb,n650_33ff58,n650_33ff58_fail kGate;
class n1387_746769,n1399_5d3ed8,n1795_6e954b,n2425_5d47d4,n5946_458344,n5999_458345,n6051_4583aa,n6102_4583ae,n6203_4583b2 kHook;
class anchoredOf_2dc32e,anchorOf_7dc084,animate_131fde,appendChildren_7f34c9,applyAttributes_7c55d7,applyHead_406c13,applyTag_72b952,armLink_352fba,breadcrumb_105216,cancel_332353,centredTop_297102,chapterOf_561e70,clampedTop_20c7a8,clearChildren_5ce3d4,close_611acf,convertMarkup_359f23,createAnchorLink_2f2e90,createBackdrop_6b20f7,createChapterPanel_6e9a68,createCloseButton_515871,createDialog_3183a9,createElement_5ef66e,createExternalLink_3273e1,createLink_14ac37,createPageLink_313693,createRecordPanel_405d5f,createVectorElement_cd7c5a,crumbsOf_605e0d,cutAtWord_5a8b9d,edgeNode_5de4c3,emitEvent_539fa0,expand_6da304,fetchPayload_ea75f0,fill_f51882,fragmentOf_255e12,headOf_5e8148,hide_1f65a7,hrefOf_1d9a0c,isInside_463a1d,isNamed_249cae,isNodeFragment_4d1f91,jumpTo_7fd2cd,labelledRow_775517,linkEnd_43049b,linkOf_5ffe0b,listPages_264794,loadContent_f33e5f,loadPayload_653f57,loadReference_513437,loadReferences_77d4fb,markActive_747038,metaRow_165a30,mountMenu_e8e5be,mountOverlay_5d48cd,mountReference_5c8dd3,navigate_1ed1cd,observeAnimations_62b7da,onMutate_c51030,ontologyTarget_78da62,open_13f6d8,pageFromPath_73300d,pageHead_6b46b8,pagePath_236be6,panelsOf_304373,pathOnly_afc730,payloadOfHref_7be11f,payloadPath_593ebc,placePanel_107975,plainMarkdown_674887,plainText_28db10,primeReplay_3152d5,principleOf_30f5db,refOfAnchor_a2a52a,relatedOf_5cfb98,render_49bf68,replay_31a953,required_12bbba,reveal_567aea,scan_186907,schemaOf_2a5508,scroller_54f5cd,scrollToId_24c56c,secondaryTab_2ffe9a,sectionsOf_1b17f1,segmentsOf_42779e,settle_7bfd98,settleAfter_1337f6,show_576c1f,specOf_45eece,staggerDelay_66acbb,start_1f92df,startRouting_3aa186,subscribeEvent_6a3796,summarizeMarkup_389549,summaryRow_3837aa,tabFromPath_668596,tabHead_7ff612,tabLink_1369ee,tabPath_35c8ab,targetOfHref_6f744f,teardown_7b66f2,titleRow_6135bd,trackElement_30afd1,travel_33a6f3,webPage_382ec9 kMethod;
class n1098_6f83a8,n2032_5661b8,n2077_5661b8,n5380_4944b1,n5797_4944c2,n752_7ee755 kState;
```

## Containers on the spine

Every file on the tree tab carries its subject, its concern and, where the name declares one, its variant, read off the file name the way [placement is a grammar](11-Methodology.Build#placement-is-a-grammar) parses it, and every concern is tagged to a layer of [the layer spine](15-Architecture.Model#the-layer-spine). The layers the tree lands on are [C1·a the layers](#containers-on-the-spine-panel-a), and what moves between the containers at runtime is [C1·b data flow](#containers-on-the-spine-panel-b).

### Roles, slots and layers

A folder's role is read from its depth and its name: the first folder under the member is a container, a folder whose name is a concern folder is a concern, and anything between is a subject folder that exists only because two sets of one concern must not merge. A file whose name the grammar cannot parse carries no slots and no layer, and the page says so rather than guessing one.

The layer a file lands on is a derivation from its concern and never a fact somebody typed, which is why the same file shows the same layer on this page and in every check that reads the tree. A folder shows the layer of its concern, and a container shows none, because a container groups by axis and not by layer.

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
applyHead_406c13["applyHead"]
createElement_5ef66e["createElement"]
expand_6da304["expand"]
n1098_6f83a8["open"]
n2032_5661b8["left"]
n2077_5661b8["top"]
n5380_4944b1["title"]
n5797_4944c2["textContent"]
n752_7ee755["className"]
placePanel_107975["placePanel"]
applyHead_406c13 -.->|writes| n5380_4944b1
applyHead_406c13 -.->|writes| n5797_4944c2
createElement_5ef66e -.->|writes| n5797_4944c2
createElement_5ef66e -.->|writes| n752_7ee755
expand_6da304 -.->|writes| n1098_6f83a8
placePanel_107975 -.->|writes| n2032_5661b8
placePanel_107975 -.->|writes| n2077_5661b8
classDef kCollab stroke:#7a5c1e,stroke-width:2px;
classDef kEntry stroke:#2f6f4f,stroke-width:2px;
classDef kGate stroke:#8a3324,stroke-width:2px;
classDef kHook stroke:#3a5a8a,stroke-width:2px;
classDef kMethod stroke:#555555,stroke-width:2px;
classDef kState stroke:#5a3a8a,stroke-width:2px;
class applyHead_406c13,createElement_5ef66e,expand_6da304,placePanel_107975 kMethod;
class n1098_6f83a8,n2032_5661b8,n2077_5661b8,n5380_4944b1,n5797_4944c2,n752_7ee755 kState;
```

## What the diagnoses found

The diagnoses are the schema applied to the graph: a call cycle, a definition nothing consumes, a definition declared twice, a file that reaches across too many concerns, and an import cycle between modules. What they found is [D1·a the findings](#what-the-diagnoses-found-panel-a), and a zero there is a measured zero, the difference [unknown is not pass](12-Methodology.Verify#unknown-is-not-pass) draws. One concern folder's walk is a walk, so the reading below has something to read.

### What the schema can say

Each diagnosis names the control whose absence lets the decay in, the way [an anti-pattern is a decay path](17-Architecture.Decay#an-anti-pattern-is-a-decay-path) teaches, and carries the remedy that reverses it. A finding on this page lands on the file it names, in that file's record on the tree tab, so the reader can open the walk and the source the finding is about.

A diagnosis that runs and finds nothing is different from one that never ran, which is [the honest gaps](14-Methodology.Ship#the-honest-gaps) on the architecture page. The diagnoses here are the ones the parser runs on every build; a predicate the method calls for that this parser does not compute is declared absent on that page, never assumed clean here.

```text
No anomalies. Every diagnosis ran over the whole tree and reported nothing: no call cycle, no import cycle, no dead definition, no duplicate, no reach across a concern. The graph is closed and cohesive.
```

D1·b a walk 13 steps

## Reading a walk

A walk lays every meaningful syntax node of a file on a hexagonal grid in the order the parser met them, so a file is a path the eye can follow: down when the code nests, up when it returns, sideways when it continues. The states are [E1·a the legend](#reading-a-walk-panel-a): what declares, what calls, what writes, what reads, what branches and what merely holds structure.

### States, arrows and cells

The arrows mark the direction every few steps, and a flagged cell carries the severity of the finding that flagged it. Every cell is a reference into the data the walk ships beside it, so the vector stays a shape and the text lives in a file the page reads by reference, the same way a code panel is cited from the prose.

Drag to pan, scroll to zoom, and select a cell to read what it is: the file and line, the syntax kind and the text. A folder's walk is its files in order, and a file's walk is that file alone, so the tree can be read at either scale. A walk shows syntax and never semantics; what a call resolves to is the call graph's to say, and the definitions beside each file say it.

```text
declare: declare
call: call
write: write
read: read
control: control
structure: structure
```

Documentation is covered by [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

© 2025 [Jay Baleine](https://linkedin.com/in/jay-baleine)The anatomy is derived from this site's client source on every build and published here in full.

---

[Schema](25-Ontology.Schema) · [FAQ](27-FAQ)

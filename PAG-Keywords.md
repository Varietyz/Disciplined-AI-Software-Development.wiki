<div align="center">

# 🔑 PAG Keyword Ontology

All PAG keywords are **UPPERCASE**. Organized by semantic category.<br/>
<sub>See also: <a href="PAG-Grammar">PAG Grammar (BNF)</a> · <a href="PAG-Guide">PAG Guide</a></sub>

</div>

---

## ⚡ Action Keywords

> Primary verbs that initiate operations.

<details open>
<summary><b>Input / Output</b></summary>

| Keyword | Purpose | Example |
|:--------|:--------|:--------|
| <kbd>READ</kbd> | Input acquisition | `READ file INTO data` |
| <kbd>WRITE</kbd> | Output generation | `WRITE content TO file` |
| <kbd>LOAD</kbd> | Resource acquisition | `LOAD config FROM file` |
| <kbd>EXTRACT</kbd> | Isolation | `EXTRACT data FROM source` |
| <kbd>REPORT</kbd> | Output | `REPORT findings` |
| <kbd>SEND</kbd> | Communication | `SEND message TO recipient` |

</details>

<details open>
<summary><b>Creation / Modification</b></summary>

| Keyword | Purpose | Example |
|:--------|:--------|:--------|
| <kbd>CREATE</kbd> | Construction | `CREATE artifact FROM template` |
| <kbd>DELETE</kbd> | Removal | `DELETE file_path` |
| <kbd>EXECUTE</kbd> | Action invocation | `EXECUTE command WITH params` |
| <kbd>ADD</kbd> | Add to collection | `ADD item TO list` |
| <kbd>APPEND</kbd> | Append to end | `APPEND value TO array` |
| <kbd>INSERT</kbd> | Insert at position | `INSERT item AT index` |
| <kbd>REMOVE</kbd> | Remove from collection | `REMOVE item FROM list` |
| <kbd>MOVE</kbd> | Relocation | `MOVE file TO destination` |
| <kbd>COPY</kbd> | Duplication | `COPY file TO backup` |
| <kbd>RENAME</kbd> | Name modification | `RENAME file TO newname` |
| <kbd>MERGE</kbd> | Combination | `MERGE sources INTO target` |
| <kbd>SPLIT</kbd> | Division | `SPLIT data BY delimiter` |
| <kbd>CONVERT</kbd> | Transformation | `CONVERT data TO format` |

</details>

<details open>
<summary><b>Analysis / Discovery</b></summary>

| Keyword | Purpose | Example |
|:--------|:--------|:--------|
| <kbd>FIND</kbd> | Discovery | `FIND pattern IN scope` |
| <kbd>ANALYZE</kbd> | Inspection | `ANALYZE target FOR condition` |
| <kbd>VALIDATE</kbd> | Verification | `VALIDATE state AGAINST schema` |
| <kbd>VERIFY</kbd> | Confirmation | `VERIFY condition` |
| <kbd>INVESTIGATE</kbd> | Deep analysis | `INVESTIGATE issue` |
| <kbd>DETERMINE</kbd> | Decision making | `DETERMINE outcome` |
| <kbd>COMPARE</kbd> | Comparison | `COMPARE a AGAINST b` |
| <kbd>COLLECT</kbd> | Aggregation | `COLLECT items INTO container` |
| <kbd>FILTER</kbd> | Selection | `FILTER items WHERE condition` |
| <kbd>SORT</kbd> | Ordering | `SORT items BY criteria` |
| <kbd>RANK</kbd> | Prioritization | `RANK items BY score` |
| <kbd>ORDER</kbd> | Arrangement | `ORDER items BY key` |
| <kbd>REDUCE</kbd> | Aggregation | `REDUCE items TO value` |
| <kbd>LINK</kbd> | Association | `LINK source TO target` |
| <kbd>MARK</kbd> | Annotation | `MARK item AS complete` |

</details>

<details open>
<summary><b>Flow Control / State</b></summary>

| Keyword | Purpose | Example |
|:--------|:--------|:--------|
| <kbd>WAIT</kbd> | Timing control | `WAIT FOR condition` |
| <kbd>ATTEMPT</kbd> | Trial operation | `ATTEMPT operation` |
| <kbd>FAIL</kbd> | Error termination | `FAIL WITH message` |
| <kbd>EXIT</kbd> | Exit execution | `EXIT 1` |
| <kbd>RETURN</kbd> | Return value | `RETURN result` |
| <kbd>ITERATE</kbd> | Repetition | `ITERATE operation` |
| <kbd>ENFORCE</kbd> | Constraint application | `ENFORCE rule` |
| <kbd>EVIDENCE</kbd> | Proof provision | `EVIDENCE claim` |
| <kbd>PROPAGATE</kbd> | Change distribution | `PROPAGATE updates` |
| <kbd>FINALIZE</kbd> | Completion | `FINALIZE operation` |
| <kbd>BACKUP</kbd> | Preservation | `BACKUP file TO location` |
| <kbd>RESTORE</kbd> | Recovery | `RESTORE FROM backup` |

</details>

---

## 🔀 Control Flow Keywords

> Flow control structures that mirror programming constructs.

| Keyword | Purpose | Example |
|:--------|:--------|:--------|
| <kbd>IF</kbd> / <kbd>ELSE</kbd> | Conditional | `IF condition: action` |
| <kbd>FOR EACH</kbd> | Iteration | `FOR EACH item IN list:` |
| <kbd>WHILE</kbd> | Conditional loop | `WHILE condition: action` |
| <kbd>TRY</kbd> / <kbd>CATCH</kbd> | Exception handling | `TRY: op CATCH: handle` |
| <kbd>EXCEPT</kbd> / <kbd>FINALLY</kbd> | Recovery / Cleanup | `FINALLY: cleanup` |
| <kbd>MATCH</kbd> / <kbd>CASE</kbd> | Pattern matching | `MATCH value: CASE x: ...` |
| <kbd>DEFAULT</kbd> | Fallback case | `DEFAULT: fallback` |
| <kbd>WHEN</kbd> | Event trigger | `WHEN event: action` |
| <kbd>UNLESS</kbd> | Negated conditional | `UNLESS condition: action` |
| <kbd>UNTIL</kbd> | Loop terminator | `UNTIL done` |
| <kbd>GUARD</kbd> | Early exit | `GUARD cond ELSE: exit` |
| <kbd>BREAK</kbd> / <kbd>CONTINUE</kbd> | Loop control | `BREAK` |
| <kbd>GOTO</kbd> | Jump to label | `GOTO label` |
| <kbd>START</kbd> / <kbd>END</kbd> | Flow markers | `START process ... END` |
| <kbd>STOP</kbd> | Termination | `STOP` |
| <kbd>LOOP</kbd> | Loop marker | `LOOP BACKTO step` |
| <kbd>STEP</kbd> | Step marker | `STEP 1: action` |
| <kbd>RULE</kbd> | Rule definition | `RULE name: body` |

---

## 📦 Declaration Keywords

> Variable and type declarations.

| Keyword | Purpose | Example |
|:--------|:--------|:--------|
| <kbd>DECLARE</kbd> | Typed declaration | `DECLARE x: string` |
| <kbd>SET</kbd> | Assignment | `SET name = value` |
| <kbd>DEFINE</kbd> | Constant | `DEFINE PI = 3.14` |
| <kbd>LET</kbd> | Local binding | `LET temp = expr` |
| <kbd>CONST</kbd> | Immutable | `CONST MAX = 100` |

> **Rule:** `DECLARE` before `SET`. Always.

---

## 🛡️ Modifier Keywords

> Constraint qualifiers that express behavioral expectations.

| Keyword | Strength | Example |
|:--------|:---------|:--------|
| <kbd>MUST</kbd> | Mandatory | `MUST validate first` |
| <kbd>ALWAYS</kbd> | Invariant | `ALWAYS log changes` |
| <kbd>NEVER</kbd> | Prohibition | `NEVER delete without backup` |
| <kbd>REQUIRED</kbd> | Necessity | `REQUIRED field` |
| <kbd>MANDATORY</kbd> | Obligation | `MANDATORY check` |
| <kbd>CRITICAL</kbd> | High priority | `CRITICAL validation` |
| <kbd>ABSOLUTE</kbd> | No exceptions | `ABSOLUTE rule` |
| <kbd>FORBIDDEN</kbd> | Absolute ban | `FORBIDDEN: direct DB` |

---

## 🔗 Coordination Keywords

> Concurrent and asynchronous operations.

| Keyword | Purpose | Example |
|:--------|:--------|:--------|
| <kbd>AWAIT</kbd> | Async wait | `AWAIT op INTO result` |
| <kbd>PARALLEL</kbd> | Concurrent | `PARALLEL: tasks END` |
| <kbd>DELEGATE</kbd> | Task handoff | `DELEGATE task TO agent` |
| <kbd>QUEUE</kbd> | Task queuing | `QUEUE operation` |
| <kbd>RETRY</kbd> | Retry on failure | `RETRY operation` |

---

## 🔄 State Machine Keywords

| Keyword | Example |
|:--------|:--------|
| <kbd>STATE_MACHINE</kbd> | `STATE_MACHINE workflow:` |
| <kbd>STATE</kbd> | `STATE pending:` |
| <kbd>TRANSITION</kbd> | `TRANSITION FROM a TO b` |
| <kbd>ON</kbd> | `ON approval` |
| <kbd>ENTRY</kbd> / <kbd>EXIT</kbd> | `ENTRY: notify` |

---

## 📊 DAG Keywords

| Keyword | Example |
|:--------|:--------|
| <kbd>DAG</kbd> | `DAG pipeline:` |
| <kbd>NODE</kbd> | `NODE build:` |
| <kbd>DEPENDS_ON</kbd> | `DEPENDS_ON [a, b]` |
| <kbd>AFTER</kbd> / <kbd>BEFORE</kbd> | `AFTER compile` |
| <kbd>PARALLEL_GROUP</kbd> | `PARALLEL_GROUP: a, b` |

---

## 📋 Priority Queue Keywords

| Keyword | Example |
|:--------|:--------|
| <kbd>PRIORITY_QUEUE</kbd> | `PRIORITY_QUEUE tasks:` |
| <kbd>ENQUEUE</kbd> | `ENQUEUE task TO q PRIORITY = 10` |
| <kbd>DEQUEUE</kbd> | `DEQUEUE FROM q TO next` |
| <kbd>PEEK</kbd> | `PEEK queue` |
| <kbd>HEAPIFY</kbd> | `HEAPIFY queue` |
| <kbd>COMPARE_BY</kbd> | `COMPARE_BY priority` |

---

## 📄 Document Types & Verbs

> Used in declarations: `THIS {TYPE} {VERB} description`

| Type | Default Verb | Purpose |
|:-----|:-------------|:--------|
| <kbd>AGENT</kbd> | PERFORMS | AI agent behavior |
| <kbd>WORKFLOW</kbd> | EXECUTES | Multi-phase process |
| <kbd>POLICY</kbd> | ENFORCES | Constraint system |
| <kbd>TEMPLATE</kbd> | IMPLEMENTS | Reusable pattern |
| <kbd>CHECKLIST</kbd> | PROVIDES | Task tracking |
| <kbd>PROTOCOL</kbd> | DEFINES | Standard procedures |
| <kbd>TASK</kbd> | EXECUTES | Single objective |
| <kbd>INSTRUCTION</kbd> | IS | General guidance |
| <kbd>PROMPT</kbd> | IS | LLM interaction |
| <kbd>COMMAND</kbd> | EXECUTES | Executable command |
| <kbd>TEST</kbd> | PERFORMS | Test specification |

---

## 🔗 Contextual Prepositions

> Establish relationships between keywords and their targets.

| Preposition | Meaning | Example |
|:------------|:--------|:--------|
| <kbd>INTO</kbd> | Destination | `READ file INTO data` |
| <kbd>FROM</kbd> | Source | `EXTRACT FROM response` |
| <kbd>WITH</kbd> | Association | `EXECUTE WITH params` |
| <kbd>USING</kbd> | Instrument | `VALIDATE USING schema` |
| <kbd>FOR</kbd> | Purpose | `SEARCH FOR pattern` |
| <kbd>IN</kbd> | Containment | `FIND key IN object` |
| <kbd>TO</kbd> | Target | `WRITE TO file` |
| <kbd>AS</kbd> | Alias | `BIND result AS alias` |
| <kbd>BETWEEN</kbd> | Range | `value BETWEEN 1 AND 10` |
| <kbd>AGAINST</kbd> | Comparison | `VALIDATE AGAINST schema` |
| <kbd>BASED_ON</kbd> | Foundation | `CREATE BASED_ON template` |
| <kbd>WITHOUT</kbd> | Exclusion | `EXECUTE WITHOUT logging` |
| <kbd>WHERE</kbd> | Filter | `FIND WHERE x > 0` |

---

<div align="center">
<sub>Source: <a href="https://banes-lab.com/pag">PAG Specification</a> · <a href="https://github.com/Varietyz/Disciplined-AI-Software-Development">Repository</a></sub>
</div>

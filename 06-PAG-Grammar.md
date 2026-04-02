<div align="center">

# 📜 PAG Formal Grammar (BNF)

PAG is defined by a **Context-Free Grammar** (CFG) in BNF notation. Five rule categories.

<sub>See also: <a href="PAG-Keywords">PAG Keywords</a> · <a href="PAG-Guide">PAG Guide</a> · <a href="https://banes-lab.com/pag">Full Specification</a></sub>

</div>

---

## · 📄 Planning Rules

Document structure, phases, validation gates, meta information.

```bnf
<instruction>    ::= <frontmatter> <optional_meta_block> <optional_document_declaration> <body>
<frontmatter>    ::= "---" <yaml_content> "---"

<document_declaration> ::= "THIS" <document_type> <document_verb> <description>
<document_type>  ::= "AGENT" | "COMMAND" | "TASK" | "WORKFLOW" | "INSTRUCTION"
                   | "TEST" | "TEMPLATE" | "POLICY" | "PROTOCOL" | "CHECKLIST" | "PROMPT"
<document_verb>  ::= "IS" | "ENFORCES" | "EXECUTES" | "HAS" | "PERFORMS"
                   | "PROVIDES" | "IMPLEMENTS" | "DEFINES" | "MANAGES" | "COORDINATES"

<body>           ::= <phase>+

<meta_block>     ::= "%%" "META" "%%" ":" <meta_field>+
<meta_field>     ::= "intent" ":" <string>
                   | "context" ":" <string>
                   | "objective" ":" <string>
                   | "priority" ":" ("high" | "medium" | "low")
                   | "recursion_limit" ":" <number>

<phase>          ::= <phase_header> <phase_body>
<phase_header>   ::= "#" "PHASE" <phase_number> ":" <phase_title>
                   | "#" <phase_type> ":" <phase_title>
<phase_type>     ::= "SETUP" | "ACTION" | "ANALYZE" | "CLEANUP"
                   | "FIND" | "INVESTIGATE" | "EXTRACT" | "FINALIZE"
<phase_body>     ::= (<directive> | <validation_gate>)+

<validation_gate>  ::= <gate_marker> <check_item>+
<gate_marker>      ::= "VALIDATION" "GATE" ":"
<check_item>       ::= "✅" <check_condition>
                     | "ASSERT" <check_condition>
                     | "IF" "FAIL" ":" <directive>+

<rule_declaration> ::= "RULE" <rule_name> ":" <rule_body>
<step_statement>   ::= "STEP" <step_identifier> ":" <directive>+
```

---

## · 📝 Statement Rules

Directives, actions, control flow, declarations.

```bnf
<directive>      ::= <action_expr> | <control_flow> | <declaration_statement>
                   | <transform_statement> | <discovery_statement>
                   | <iteration_statement> | <function_declaration>
                   | <announcement_statement>

<action_expr>    ::= <action_verb> <modifier>* <action_target> <optional_action_args>
<action_verb>    ::= "EXECUTE" | "READ" | "WRITE" | "REMOVE" | "ANALYZE"
                   | "CREATE" | "FIND" | "REPORT" | "COLLECT" | "EXTRACT"
                   | "LINK" | "DETERMINE" | "INVESTIGATE" | "FILTER"
                   | "COMPARE" | "MARK" | "SORT" | "RANK" | "ORDER"
                   | "INSERT" | "APPEND" | "ADD" | "MOVE" | "COPY"
                   | "GLOB" | "GREP" | "SET" | "ITERATE" | "ATTEMPT"
                   | "FAIL" | "EXIT" | "RETURN" | "WAIT" | "SEND"
                   | "REDUCE" | "PROPAGATE" | "FINALIZE" | "EVIDENCE"
<modifier>       ::= "MUST" | "NEVER" | "ALWAYS" | "REQUIRED" | "MANDATORY"

<control_flow>   ::= <if_statement> | <for_loop> | <while_loop>
                   | <try_catch> | <goto_statement> | <flow_marker>

<if_statement>   ::= "IF" <condition> ":" <directive>+
                     ("ELSE" "IF" <condition> ":" <directive>+)*
                     ("ELSE" ":" <directive>+)?
<for_loop>       ::= "FOR" "EACH" <iterator> "IN" <collection> ":" <directive>+
<while_loop>     ::= "WHILE" <condition> ":" <directive>+
<try_catch>      ::= "TRY" ":" <directive>+ "CATCH" <exception_var>? ":" <directive>+
<goto_statement> ::= "GOTO" <label_identifier>
<flow_marker>    ::= "START" <identifier>? | "LOOP" ("BACKTO" <identifier>)? | "END" | "STOP"

<declaration_statement> ::= "SET" <variable_name> "=" <expression>
                          | "DECLARE" <variable_name> ":" <type_annotation>
<type_annotation>       ::= "string" | "number" | "boolean" | "array" | "object" | "file"

<discovery_statement>   ::= "GLOB" <pattern> ("IN" <scope>)?
                          | "GREP" <search_pattern> ("IN" <search_scope>)?
                          | "FIND" <search_term> "IN" <search_location>

<function_declaration>  ::= "FUNCTION" <function_name> "(" <param_list>? ")" ":" <directive>+
<announcement_statement> ::= "REPORT" <message>
```

---

## · 🔢 Expression Rules

Operators, literals, lexical elements.

```bnf
<expression>     ::= <pipeline_expr>
<pipeline_expr>  ::= <logical_or_expr> ("|>" <logical_or_expr>)*
<logical_or_expr>  ::= <logical_and_expr> ("OR" <logical_and_expr>)*
<logical_and_expr> ::= <equality_expr> ("AND" <equality_expr>)*
<equality_expr>    ::= <relational_expr> (("===" | "!==") <relational_expr>)*
<relational_expr>  ::= <additive_expr> (("<" | ">" | "<=" | ">=") <additive_expr>)*

<primary_expr>   ::= <array_literal> | <object_literal> | <literal>
                   | <identifier> | "(" <expression> ")"
<array_literal>  ::= "[" (<expression> ("," <expression>)*)? "]"
<object_literal> ::= "{" (<key_value_pair> ("," <key_value_pair>)*)? "}"

<identifier>     ::= <letter> (<letter> | <digit> | "_" | "-")*
<literal>        ::= <number> | <string> | <boolean>
<string>         ::= '"' <char>* '"' | "'" <char>* "'"
<boolean>        ::= "true" | "false"
```

---

## · 🔗 Coordination Rules

Async, state machines, DAGs, tool invocations.

```bnf
<await_statement>  ::= "AWAIT" <expression> ("INTO" <identifier>)?
<parallel_block>   ::= "PARALLEL" ":" <directive>+ "END"

<state_machine_declaration> ::= "STATE_MACHINE" <name> ":" <state_definition>+ <transition_definition>+
<state_definition>          ::= "STATE" <state_name> ("ENTRY" ":" <directive>+)? ("EXIT" ":" <directive>+)?
<transition_definition>     ::= "TRANSITION" "FROM" <state_name> "TO" <state_name>
                                "ON" <event_name> ("GUARD" ":" <condition>)?

<dag_declaration>  ::= "DAG" <name> ":" <dag_item>+
<dag_item>         ::= <node_definition> | <parallel_group>
<node_definition>  ::= "NODE" <node_name> ("DEPENDS_ON" <dependency_list>)?
                       ("AFTER" <dependency_list>)? ":" <directive>+
<parallel_group>   ::= "PARALLEL_GROUP" ":" <node_name_list>

<priority_queue_declaration> ::= "PRIORITY_QUEUE" <queue_name> ("COMPARE_BY" <function>)? ":"
<enqueue_statement>          ::= "ENQUEUE" <value> "TO" <queue_name> ("PRIORITY" "=" <number>)?
<dequeue_statement>          ::= "DEQUEUE" "FROM" <queue_name> ("TO" <variable>)?

<tool_invocation> ::= <tool_verb> <tool_target> ("WITH" <tool_param_list>)? ("->" | "INTO" <identifier>)?
<tool_verb>       ::= "READ" | "WRITE" | "EDIT" | "GLOB" | "GREP"
                    | "BASH" | "TASK" | "ASK_USER" | "WEB_FETCH" | "WEB_SEARCH"
                    | "SKILL" | "MCP_EXECUTE"
```

---

## · 🎨 Flowchart Rules

Visual flow definitions.

```bnf
<flowchart_declaration> ::= "FLOWCHART" <name> ("LAYOUT" <layout>)? ":" <flowchart_body>
<flowchart_layout>      ::= "vertical" | "horizontal" | "lr" | "rl" | "tb" | "bt"
<flowchart_node>        ::= <label> <shape>
<flowchart_edge>        ::= <source> <arrow> <target> (":" <label>)?
<flowchart_branch>      ::= <source> "/" <condition> "→" <target>
<arrow>                 ::= "→" | "↓" | "↑" | "←" | "↔" | "-->" | "==>"

<mermaid_declaration>   ::= "MERMAID" <type> ":" <mermaid_body>
<mermaid_type>          ::= "flowchart" | "graph" | "sequence" | "class" | "state" | "er"
```

---

## · 📊 Grammar Properties

| Property | Value |
|:---------|:------|
| Type | Context-Free Grammar (CFG) |
| Rule categories | 5 (planning, statement, expression, coordination, flowchart) |
| Action verbs | 40+ |
| Control flow keywords | 27 |
| Document types | 11 |
| Document verbs | 11 |

---

<div align="center">
<sub>Source: <a href="https://banes-lab.com/pag">PAG Specification</a> · <a href="https://github.com/Varietyz/Disciplined-AI-Software-Development">Repository</a></sub>
</div>

# Deterministic building blocks for reproducible agent-work visualizations

This file covers the model-free ingredients rudie can use to turn a repository and an agent trace into views that stay reproducible. It covers four groups: structural diff engines and change classification, open schemas for agent traces and tool calls, declarative and deterministic presentation, and primary sources on multi-level summaries and provenance. Work that requires a model to draw or write the content is out of scope. A model may still choose which view to show.

## Summary

- Model-free structural diff is solved per file. GumTree and RefactoringMiner emit edit scripts and named refactorings, Difftastic emits syntax diffs, and Git flags renames, copies and moved lines. Language coverage differs, and all depend on pinned tool versions.
- ATIF is the only surveyed trace format with first-class file changes. Its `file_write` canonical action carries path, operation, unified diff, line counts and SHA-256 digests. Its step metrics carry tokens, `cost_usd`, duration and retry count.
- ATIF v2.0 is a draft released 2026-11-25. v1.8 is the current finalized version. The v2.0 spec defines a deterministic consolidation from event stream to steps and trajectories.
- OpenTelemetry GenAI and OpenInference cover spans, agent invocations, tool calls, tokens and durations. OpenInference also defines `llm.cost.*`. Neither defines a file-change field, and OpenTelemetry GenAI is still in Development status.
- Vega-Lite and Vega accept inline data and a fixed JSON spec in one file. Vega-Lite selections can drive linked views, filtering and overview plus detail. Graphviz and Mermaid produce static diagrams only.
- The multi-level design case rests on primary sources: Shneiderman's overview first mantra, Furnas' fisheye, Cockburn et al.'s review, and Pirolli and Card's information scent. Sandve et al. Rules 7 and 8 and yProv4DV supply the reproducibility checklist; Koop et al. warn that provenance alone does not guarantee understanding.
- Determinism is conditional. The specs fix the transform and rendering rules, but none of the sources confirms byte-identical output across renderer versions or fonts. Provenance must pin the renderer version too.

## Comparison table

| Name | Year | Input data | More than one level of detail | Computed deterministically | AI involved |
| --- | --- | --- | --- | --- | --- |
| GumTree | 2014 | Two source files or syntax trees | No | Yes, given pinned version, parsers and hyperparameters | None |
| RefactoringMiner | 2022 | Git history, commit range or two directories | Partial, refactoring list links to AST diffs | Yes, rule and AST based | None |
| Difftastic | 2018 | Two files or a Git diff | No | Yes, given pinned version and parsers | None |
| Git rename, copy and move detection | 2026 docs | File pairs in a Git diff | No | Yes, similarity heuristic with a set threshold | None |
| OpenTelemetry GenAI semantic conventions | 2026 | OTLP spans, metrics and events | Partial, span tree and attributes | N/A, schema for telemetry | None |
| OpenInference | 2023 | OTLP spans | Partial, trace tree and span kinds | N/A, schema for telemetry | None |
| ATIF | 2026 | JSONL event stream or trajectory records | Yes, trajectory, step, action and lineage records | Yes, explicit consolidation algorithm | None |
| AG-UI | 2025 | Streaming agent event stream | Partial, run and step boundaries plus tool events | N/A, protocol schema | None |
| Vega-Lite | 2017 | Tabular data plus JSON specification | Yes, selections, linked views, zoom, filter, tooltips | Compiler is rule based; byte identity not confirmed | None |
| Vega | 2016 | JSON specification with data, transforms and signals | Yes, declarative interaction and linked views | Runtime is rule based; byte identity not confirmed | None |
| Graphviz DOT and dot layout | 2026 docs | Graph as text | No | Layout algorithm is fixed; byte identity not confirmed | None |
| Mermaid | 2014 | Diagram as text | No | Layout algorithm is fixed; byte identity not confirmed | None |
| Shneiderman task by data type taxonomy | 1996 | Not applicable, design principle | Yes, the seven tasks include overview, zoom, filter and details on demand | N/A | None |
| Furnas generalized fisheye views | 1986 | Not applicable, design principle | Yes, focus and context in one view | N/A | None |
| Cockburn et al. review | 2008 | Not applicable, review | Yes, compares overview plus detail, zooming, focus plus context and cues | N/A | None |
| Pirolli and Card information foraging | 1999 | Not applicable, theory | Yes, patch selection and within-patch search | N/A | None |
| PROV-O | 2013 | Provenance assertions | Partial, incremental term sets for more detail | N/A, data model | None |
| Sandve et al. ten rules | 2013 | Not applicable, guidance | Yes, Rule 8 asks for layers of increasing detail | N/A | None |
| Koop et al. provenance and reproducibility | 2023 | Not applicable, position paper | N/A | N/A | None |
| yProv4DV | 2026 | Python visualization script, its inputs and outputs | No, capture and audit layer | Capture is automatic; re-execution depends on pinned environment | None |

## Items

### GumTree (2014, tool)

- Source: https://github.com/GumTreeDiff/gumtree
- What it shows: it parses two source files into syntax trees, matches nodes, and outputs node mappings plus an edit script of insert, delete, update and move actions. The README lists C, Java, JavaScript, Python, R and Ruby. It is a Java library and a command line tool. License is LGPL-3.0 per the GitHub API.
- Levels of detail: single level. It returns an edit script and mappings. An overview has to aggregate those records.
- How it is computed: fixed tree matching and edit script generation. The output depends on version, parser and hyperparameters; the README cites a 2023 paper on hyperparameter optimization for AST differencing.
- AI involvement: none.
- Evidence of usefulness: 1,342 stars and 190 forks on GitHub on 2026-12-18. No user study found.
- Relevance to rudie: it supplies fine-grained structural change units that are more meaningful than line hunks, and it can feed a per-file summary.
- Verification: fetched primary source

### RefactoringMiner (2022, tool)

- Source: https://github.com/tsantalis/RefactoringMiner
- What it shows: it detects refactorings in project history and, since version 3.0, generates AST diffs at commit, pull request and commit range level. The current README lists Java, Python, Kotlin, TypeScript, JavaScript, C/C++ and C#. The CLI emits JSON. It is a Java library and a CLI. License is MIT.
- Levels of detail: partial. The browser view lists refactorings with links to AST diffs, supports a single page view and allows on-demand diff generation for any file pair. There is no project-level aggregate view in the fetched material.
- How it is computed: rule-based refactoring detection and AST diffing. No model is involved. Results depend on the release and benchmark.
- AI involvement: none.
- Evidence of usefulness: the README lists JabRef as a project using its diff tool for code review and publishes precision and recall benchmarks. No user study found.
- Relevance to rudie: named refactorings such as Move Method, Rename Class and Extract Method can collapse noisy edits into labels a reader recognizes.
- Verification: fetched primary source

### Difftastic (2018, tool)

- Source: https://github.com/Wilfred/difftastic
- What it shows: a command line structural diff. It parses files with tree-sitter and compares syntax trees, then prints a human-readable diff that highlights changed syntax in context. The README claims over 30 languages and a line-oriented fallback for unknown files and parse errors. It is a CLI and integrates with Git as an external diff tool. License is MIT.
- Levels of detail: single diff view with surrounding context. No overview.
- How it is computed: structural diff as a graph problem solved with Dijkstra's algorithm, as stated in the README. Deterministic given the same version and parsers. Output is for human reading and is not a patch format.
- AI involvement: none.
- Evidence of usefulness: 26,401 stars and 570 forks on GitHub on 2026-12-18. No user study found.
- Relevance to rudie: good detail view for syntax changes without reformatting noise, but it gives up patch and machine-readable output.
- Verification: fetched primary source

### Git diff rename, copy and move detection (2026, tool)

- Source: https://git-scm.com/docs/git-diff
- What it shows: 2026 is the year of the fetched documentation; the first Git release with rename detection was not confirmed. `--find-renames` or `-M` detects renames using a similarity index threshold, 50% by default. `--find-copies` or `-C` also detects copies. `--color-moved` highlights lines moved within a diff, with block and zebra modes. `--name-status` and `--numstat` provide machine-readable file status and line counts. Git is a CLI and is licensed GPL-2.0.
- Levels of detail: single diff level. It does not classify code moves inside a file beyond moved-line coloring.
- How it is computed: similarity heuristics and line matching. Deterministic for a fixed Git version, configuration and threshold.
- AI involvement: none.
- Evidence of usefulness: built into Git and enabled through standard options. No user study found.
- Relevance to rudie: a cheap first pass over a commit can separate renames, copies and moved blocks before any parser runs.
- Verification: fetched primary source

### OpenTelemetry GenAI semantic conventions (2026, tool)

- Source: https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/README.md
- What it shows: conventions for OTLP spans, metrics and events. A step can be represented by a span in a trace, identified by trace and span IDs with parent links. Agent invocation spans define `gen_ai.invoke_agent.duration`, `gen_ai.invoke_agent.inference_calls` and `gen_ai.invoke_agent.tool_calls`. Tool execution spans define `gen_ai.operation.name`, `gen_ai.tool.name`, `gen_ai.tool.call.id`, opt-in `gen_ai.tool.call.arguments` and result, `error.type`, `process.exit.code` and `gen_ai.execute_tool.duration`. `gen_ai.conversation.id` ties a conversation together.
- Levels of detail: partial. The span tree is hierarchical and can be filtered by attributes, but the spec does not define a summary view. Content capture defaults to `NO_CONTENT` and must be opted in.
- How it is computed: schema and instrumentation, not an analysis computation. Cost is not a standard attribute in the docs I read; the README describes token counters as a proxy for cost approximation. No dedicated file-change attribute appears in the fetched docs, so a file path must be read from tool arguments or results.
- AI involvement: none. It records model and agent calls.
- Evidence of usefulness: official OpenTelemetry conventions, still marked Development. No user study found.
- Relevance to rudie: a vendor-neutral spine for steps, tool calls, durations and token use. File changes and cost need another source.
- Verification: fetched primary source

### OpenInference (2023, tool)

- Source: https://openinf.dev/spec/
- What it shows: conventions over OpenTelemetry traces, with no new wire format. `openinference.span.kind` classifies spans as `LLM`, `CHAIN`, `TOOL`, `RETRIEVER`, `AGENT`, `GUARDRAIL`, `EVALUATOR`, `PROMPT`, `DECISION` and others. Tool fields include `tool.name`, `tool.id`, `tool_call.id`, `tool_call.function.name` and arguments. LLM spans carry `llm.token_count.*` and `llm.cost.*` in USD. Span start and end times come from OpenTelemetry.
- Levels of detail: partial. A trace is a tree of spans and backends can render AI-aware views, but the spec defines data, not a visual summary.
- How it is computed: a schema for exported telemetry. No analysis algorithm is defined.
- AI involvement: none.
- Evidence of usefulness: 1,367 stars on GitHub on 2026-12-18 and an active specification. No user study found.
- Relevance to rudie: it adds cost fields and a clear tool-call model that OpenTelemetry GenAI lacks. It still has no file-change field.
- Verification: fetched primary source

### ATIF (2026, tool)

- Source: https://atif.harborframework.com/
- What it shows: the Agent Trajectory Interchange Format in JSONL. An events document is append-only. A trajectories document holds sessions, trajectories and steps. A step has `step_id`, `source`, content, actions, timestamps and `StepMetrics`. Metrics include input, output, cache and reasoning tokens, `cost_usd`, `cost_source`, `duration_ms`, time to first token and retry count. Final metrics include `total_cost_usd` with an all-or-nothing rollup and `total_duration_ms`. The `file_write` canonical action carries `path`, `operation`, a unified `diff`, `lines_added`, `lines_deleted`, `before_digest` and `after_digest`. Trajectories have lineage fields for subagents, forks, rewinds, retries, candidates and compaction.
- Levels of detail: yes at the data level. A manifest summarizes trajectories, steps hold ordered content and actions, and actions hold diffs and tool output. The spec does not provide a renderer.
- How it is computed: the spec defines a three-phase deterministic consolidation algorithm from events to trajectories. That is the clearest model-free transform in this survey.
- AI involvement: none in the schema or consolidation. It records what the agent did.
- Evidence of usefulness: new. The ATIF repository was created 2026-11-24 and had 9 stars on 2026-12-18, while host project Harbor had 8,187 stars. v2.0 is a working draft; v1.8 is the finalized specification. No user study found.
- Relevance to rudie: the strongest single input schema for rudie. It already separates steps, tool actions, file edits, cost, duration and subagent branches, with stable IDs and digests.
- Verification: fetched primary source

### AG-UI (2025, tool)

- Source: https://docs.ag-ui.com/spec/1.0/events
- What it shows: an event stream between an agent and a user-facing application. Lifecycle events include `RUN_STARTED`, `RUN_FINISHED`, `STEP_STARTED` and `STEP_FINISHED`. Tool events include `TOOL_CALL_START`, `TOOL_CALL_ARGS`, `TOOL_CALL_END` and `TOOL_CALL_RESULT`. Tool call events carry `toolCallId`, `toolCallName` and `parentMessageId`. Every event inherits a `type` and optional `timestamp`. It is transport agnostic and licensed MIT.
- Levels of detail: partial. Run and step boundaries plus tool call lifecycle support a live progress view. The event model I read defines no cost or token accounting and no file-change field.
- How it is computed: a protocol schema. Any aggregation must be added by the consumer.
- AI involvement: none. It carries agent events.
- Evidence of usefulness: 23,008 stars on GitHub on 2026-12-18. The docs describe use by CopilotKit front ends. No user study found.
- Relevance to rudie: a live progress stream for step and tool attribution, not a durable analysis format.
- Verification: fetched primary source

### Vega-Lite (2017, both)

- Source: https://vega.github.io/vega-lite/
- What it shows: a declarative JSON grammar. A specification maps tabular data to mark properties, and the compiler generates axes, legends, scales and dataflow. Data can be inline through `values` or top-level `datasets`, so one file can hold both data and specification. License is BSD-3-Clause.
- Levels of detail: yes. Selections can filter, highlight and drive scale domains in linked views. The paper states that a selection can serve as the scale domain for a secondary view, thereby constructing an overview plus detail interaction. Tooltips, panning, zooming and linked brushing are supported.
- How it is computed: a rule-based compiler with no model. The compiled structure is deterministic; byte-identical output across renderer versions and font environments is not confirmed.
- AI involvement: none in compilation or rendering. A model could propose a specification, which is separate from the reproducible pipeline.
- Evidence of usefulness: InfoVis 2017 Best Paper Award; the official site lists large organizations as users. The paper evaluates the grammar through examples, not a user study.
- Relevance to rudie: the best fit for a single file that pins data and view, with linked overview and detail and low infrastructure cost.
- Verification: fetched primary source

### Vega (2016, both)

- Source: https://vega.github.io/vega/about/
- What it shows: a lower-level declarative JSON grammar. A specification contains data transformations, visual encoding rules and interaction signals. The Vega runtime parses JSON and produces interactive web graphics. The Reactive Vega paper describes a dataflow graph where data, scene elements and input events are streaming sources. It is deployed on Wikipedia. License is BSD-3-Clause.
- Levels of detail: yes. Signals and dataflow support linked views and declarative interaction. The grammar does not impose a summary structure.
- How it is computed: a compiled dataflow graph and runtime. No model. Byte-identical output across environments is not confirmed.
- AI involvement: none.
- Evidence of usefulness: published benchmark comparisons against D3 and the earlier Vega. Wikipedia deployment is cited by the project. No user study found.
- Relevance to rudie: the escape hatch when Vega-Lite's selection model is too narrow, at the cost of a larger specification.
- Verification: fetched primary source

### Graphviz DOT and dot layout (2026, tool)

- Source: https://graphviz.org/doc/info/lang.html
- What it shows: 2026 is the year of the fetched documentation; the 1991 origin claim comes from a Graphviz forum post and was not confirmed from a primary publication. DOT is a text language for graphs and digraphs with nodes, edges, subgraphs, cluster subgraphs and attributes. The `dot` layout engine lays out directed graphs from top to bottom or left to right, aiming to avoid edge crossings and reduce edge length. It is a CLI and library with multiple layout engines. License is EPL-2.0.
- Levels of detail: no interactive levels. Clusters and rank constraints group nodes in one static layout.
- How it is computed: a fixed layout algorithm. No model. Exact byte stability across Graphviz versions is not confirmed.
- AI involvement: none.
- Evidence of usefulness: long-standing reference implementation. No user study found.
- Relevance to rudie: a fast static overview of file, package or step dependencies, suitable for a report or README.
- Verification: fetched primary source

### Mermaid (2014, tool)

- Source: https://mermaid.js.org/intro/
- What it shows: text definitions rendered to SVG or plain-text ASCII diagrams. It supports flowchart and sequence diagram syntax, a CLI (`npx mermaid render`) and embedding in Markdown tools such as GitHub, GitLab, Notion, Obsidian, VitePress, Docusaurus and Astro. License is MIT.
- Levels of detail: no. One static diagram per definition, with no built-in zoom, filter or details-on-demand.
- How it is computed: a diagram layout engine computes geometry from the text. No model. Byte stability across versions is not confirmed.
- AI involvement: none.
- Evidence of usefulness: direct integration in the listed Markdown and documentation tools. No user study found.
- Relevance to rudie: low-friction static diagrams for flow or timeline summaries, not for dense change data.
- Verification: fetched primary source

### Shneiderman task by data type taxonomy (1996, paper)

- Source: https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf
- What it shows: the Visual Information Seeking Mantra, "overview first, zoom and filter, then details-on-demand", plus seven tasks: overview, zoom, filter, details-on-demand, relate, history and extract. It names program source code as one-dimensional data and lists tasks such as seeing lines of a program that changed from the previous version. History is for undo, replay and progressive refinement.
- Levels of detail: yes. The paper defines the sequence from overview to detail and the supporting tasks.
- How it is computed: a design principle, not a computation.
- AI involvement: none.
- Evidence of usefulness: foundational and widely cited. No user study in the paper.
- Relevance to rudie: defines the navigation contract for the views and adds history and extract, which matter for an agent-work report.
- Verification: fetched primary source

### Furnas generalized fisheye views (1986, paper)

- Source: https://courses.ischool.berkeley.edu/i247/f05/readings/Furnas_GeneralizedFisheyeViews_CHI86.pdf
- What it shows: fisheye views for large information structures such as programs, databases, text, menus and maps. A Degree of Interest function assigns to each point an interest value that increases with a priori importance and decreases with distance from the focus. Formally, DOI(x|y) = API(x) - D(x,y). Nearby items get detail; remote landmarks stay visible in less detail.
- Levels of detail: yes. Focus and context share one view and one display space.
- How it is computed: a formula plus chosen definitions of a priori importance and distance. Not a model. The paper reports example displays and an evaluation.
- AI involvement: none.
- Evidence of usefulness: foundational focus-plus-context work; no controlled user study with a reported sample size found.
- Relevance to rudie: an alternative to separate overview and detail panes for long transcripts, call trees or timelines.
- Verification: fetched primary source

### Cockburn, Karlson and Bederson review (2008, paper)

- Source: https://faculty.cc.gatech.edu/~stasko/7450/Papers/cockburn-surveys08.pdf
- What it shows: a review of four ways to work at and move between focused and contextual views: overview plus detail, zooming, focus plus context, and cue-based techniques. It summarizes empirical evidence and design trade-offs.
- Levels of detail: yes. It compares mechanisms for moving across levels.
- How it is computed: review and synthesis, not a computation.
- AI involvement: none.
- Evidence of usefulness: several cited studies found overview plus detail preferred; for document comprehension no alternative was more effective. Costs include screen real estate and mental effort to integrate views. Zooming is easy to do badly, while distortion-oriented focus plus context helps rapid overview but harms relative spatial judgments. No new user study.
- Relevance to rudie: argues for a user-controlled overview and immediate feedback between overview and detail, and warns against complex zoom transitions.
- Verification: fetched primary source

### Pirolli and Card information foraging (1999, paper)

- Source: https://www.ovid.com/journals/plrev/abstract/00006832-199910000-00001~information-foraging
- What it shows: a theory of information seeking based on optimal foraging. People try to maximize the rate of valuable information. The theory includes information patch models, information scent models that infer value from proximal cues, information diet models, and the ACT-IF process model.
- Levels of detail: yes at the theory level. Readers choose patches and then search within them.
- How it is computed: a theoretical and computational process model, not a visualization algorithm.
- AI involvement: none.
- Evidence of usefulness: foundational theory with a detailed process model. No interface user study in the abstract.
- Relevance to rudie: the overview must carry scent. File names, change size, test status and risk labels tell a reader where drilling down is likely to pay off.
- Verification: fetched primary source

### PROV-O (2013, tool)

- Source: https://www.w3.org/TR/prov-o/
- What it shows: a W3C Recommendation ontology for provenance. Core terms are `prov:Entity`, `prov:Activity` and `prov:Agent`, linked by `prov:used`, `prov:wasGeneratedBy`, `prov:wasDerivedFrom`, `prov:wasAttributedTo` and `prov:wasInformedBy`, with start and end times. The example describes a bar chart generated by an illustration activity from an aggregated dataset.
- Levels of detail: not a visual interface. Terms are grouped into Starting Point, Expanded and Qualified sets, so a provenance graph can expose more detail as needed. Qualified terms attach role, time and plan to a relation.
- How it is computed: an OWL2 ontology and RDF data model. No AI.
- AI involvement: none.
- Evidence of usefulness: W3C Recommendation with an implementation report. No user study found.
- Relevance to rudie: a vocabulary for linking commit, trace, generator script, data and rendered artifact in one provenance graph.
- Verification: fetched primary source

### Sandve et al. ten simple rules (2013, paper)

- Source: https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003285
- What it shows: ten rules for reproducible computational research. Rule 1 records how each result was produced. Rule 3 archives exact program versions. Rule 5 stores intermediate results in standard formats. Rule 6 records random seeds. Rule 7 says to store the raw data behind plots. Rule 8 asks for hierarchical output that allows layers of increasing detail to be inspected, with links from summarized values to full data. Rule 9 connects text statements to results.
- Levels of detail: yes. Rule 8 prescribes overview values linked to underlying detail.
- How it is computed: guidance, not a computation.
- AI involvement: none.
- Evidence of usefulness: widely used methodological guidance. No user study.
- Relevance to rudie: Rules 1, 3, 7 and 8 are a direct checklist for generated charts and drill-down reports.
- Verification: fetched primary source

### Koop et al. provenance and reproducibility (2023, paper)

- Source: https://arxiv.org/abs/2308.06894
- What it shows: an argument that the utility of computational provenance for reproducibility is not clear-cut. It separates data provenance, process provenance, interaction provenance and insight provenance. In visualization, viewers can miss important changes or react to unimportant ones, so provenance does not remove interpretation problems. The paper presents scenarios and asks how provenance and visualizations can be better related.
- Levels of detail: not applicable. It is an analytical paper.
- How it is computed: argument and scenarios, not a computation.
- AI involvement: none.
- Evidence of usefulness: position and scenario paper. No user study in the abstract.
- Relevance to rudie: a warning that a provenance graph or derivation chain is not the same as understanding. Summaries must guide attention, not just expose lineage.
- Verification: fetched primary source

### yProv4DV (2026, both)

- Source: https://arxiv.org/abs/2603.20437
- What it shows: a lightweight Python library for reproducible visualization scripts. Through a single call it tracks inputs, outputs and source code files, with minimal code changes, and saves provenance so the figure can be reproduced. The paper is a SoftwareX submission and reports 17 pages and 4 figures.
- Levels of detail: no visual levels. It is a capture and audit layer behind a plot.
- How it is computed: automatic provenance capture during script execution. Re-execution still depends on a pinned environment. No model.
- AI involvement: none.
- Evidence of usefulness: recent preprint. No user study in the abstract.
- Relevance to rudie: the closest 2026 tool for auto-capturing artifact provenance with almost no code change.
- Verification: fetched primary source

## Gaps

- No item joins the four groups into an end-to-end workflow from repository state and agent trace to a multi-level visual summary. Rudie must define the join keys between trace steps, file diffs and produced artifacts.
- OpenTelemetry GenAI, OpenInference and AG-UI have no dedicated file-change field. Only ATIF does, through `file_write`, and ATIF v2.0 is still a draft.
- No source confirms byte-identical rendered output across renderer versions, font sets or operating systems. Pin the renderer version, data and spec rather than relying on a claim that is not verified.
- No controlled user study was found for reading summaries of agent work. The HCI evidence covers general overview, zoom and focus-plus-context interfaces.
- Diff tools depend on parser versions and configuration. Cross-version stability of edit scripts or refactoring labels is not confirmed.
- Model-free schemas capture what happened, not why. Intent must come from commit messages, pull request text or human annotation, with the usual caution about trusting agent-written text.

## Sources

Access date is 2026-12-18 for every entry. Only URLs used as evidence or opened in this session are listed. "Fetched" means the page or PDF was opened directly. "Search result only" means the URL appeared in search results and was not opened.

#### Fetched primary sources

- https://github.com/GumTreeDiff/gumtree: fetched. README, languages and citations.
- https://api.github.com/repos/GumTreeDiff/gumtree: fetched. License LGPL-3.0, stars and forks.
- https://github.com/tsantalis/RefactoringMiner: fetched. Features, languages and CLI.
- https://raw.githubusercontent.com/tsantalis/RefactoringMiner/master/LICENSE: fetched. MIT.
- https://git-scm.com/docs/git-diff: fetched. `-M`, `-C`, `--color-moved`, `--name-status` and `--numstat`.
- https://raw.githubusercontent.com/git/git/master/README.md and https://raw.githubusercontent.com/git/git/master/COPYING: fetched. GPL-2.0.
- https://github.com/Wilfred/difftastic: fetched. Usage, algorithm, languages and MIT license.
- https://api.github.com/repos/Wilfred/difftastic: fetched. Creation date, stars and forks.
- https://raw.githubusercontent.com/Wilfred/difftastic/master/CHANGELOG.md: fetched. 0.72 release, 2026-10-29.
- https://github.com/open-telemetry/semantic-conventions-genai: fetched. Repository overview.
- https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/README.md: fetched. Status, operations, content capture, token metrics and cost proxy note.
- https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md: fetched. Tool span attributes, error fields and duration metric.
- https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/invoke-agent.md: fetched. Agent span metrics.
- https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md: returned 404.
- https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md: returned 404.
- https://openinf.dev/spec/: fetched. Data model and specification index.
- https://openinf.dev/spec/attributes/semantic-conventions.html: seen in search results. Span kinds and tool attributes.
- https://openinf.dev/spec/general/span-kinds.html: seen in search results. Span kinds list.
- https://openinf.dev/spec/spans/llm.html: fetched. Token counts and `llm.cost.*`.
- https://github.com/Arize-ai/openinference/blob/main/spec/content/tool-calling.md: seen in search results. Tool call and result fields.
- https://api.github.com/repos/Arize-ai/openinference: fetched. Creation date, stars and Apache-2.0.
- https://atif.harborframework.com/: fetched. Overview, deterministic consolidation and metrics examples.
- https://atif.harborframework.com/spec/v2.0.md: fetched. Draft status, date, steps, actions, metrics, lineage and consolidation.
- https://atif.harborframework.com/spec/v2.0/references/canonical-actions.md: fetched. `file_write` fields.
- https://api.github.com/repos/harbor-framework/atif and https://api.github.com/repos/harbor-framework/harbor: fetched. Creation dates, stars and Apache-2.0.
- https://docs.ag-ui.com/spec/1.0/events: fetched, redirecting to the site's full documentation text. Event model.
- https://docs.ag-ui.com/concepts/architecture: fetched. Lifecycle, step and tool event categories.
- https://api.github.com/repos/ag-ui-protocol/ag-ui: fetched. Creation date, stars and MIT.
- https://vega.github.io/vega-lite/: fetched. Grammar, compiler, interaction and user list.
- https://vega.github.io/vega-lite/docs/data.html: fetched. Inline data and `datasets`.
- https://vega.github.io/vega-lite/docs/: returned an almost empty overview page.
- https://vis.mit.edu/pubs/vega-lite/: fetched. Paper abstract and citation.
- https://raw.githubusercontent.com/vega/vega-lite/main/LICENSE: fetched. BSD-3-Clause.
- https://vega.github.io/vega/about/: fetched. Grammar, runtime, interaction and Wikipedia use.
- https://vis.mit.edu/pubs/reactive-vega/: fetched. Paper abstract and citation.
- https://raw.githubusercontent.com/vega/vega/main/LICENSE: fetched. BSD-3-Clause.
- https://graphviz.org/doc/info/lang.html: fetched. DOT syntax, clusters and ranks.
- https://graphviz.org/docs/layouts/dot/: fetched. Directed layout description.
- https://graphviz.org/license/: fetched. EPL-2.0.
- https://mermaid.js.org/intro/: fetched. Rendering, CLI and Markdown integrations.
- https://raw.githubusercontent.com/mermaid-js/mermaid/develop/LICENSE: fetched. MIT and 2014 copyright start.
- https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf: fetched. Mantra, tasks and source-code example.
- https://courses.ischool.berkeley.edu/i247/f05/readings/Furnas_GeneralizedFisheyeViews_CHI86.pdf: fetched. Degree of Interest formula and scope.
- https://faculty.cc.gatech.edu/~stasko/7450/Papers/cockburn-surveys08.pdf: fetched. Four mechanisms, empirical review and recommendations.
- https://www.microsoft.com/en-us/research/publication/a-review-of-overviewdetail-zooming-and-focuscontext-interfaces/: fetched. Abstract and publication record.
- https://www.ovid.com/journals/plrev/abstract/00006832-199910000-00001~information-foraging: fetched. Abstract of Pirolli and Card.
- https://www.w3.org/TR/prov-o/: fetched. PROV-O classes, properties, term groups and chart example.
- https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003285: fetched. Ten rules text.
- https://arxiv.org/abs/2308.06894: fetched. Abstract and submission date.
- https://arxiv.org/abs/2603.20437: fetched. Abstract, version dates and SoftwareX note.

#### Search result only or not opened as primary

- https://ieeexplore.ieee.org/document/7539624/: search result only. Vega-Lite publication record.
- https://doi.org/10.1109/tvcg.2016.2599030: search result only. Vega-Lite DOI and abstract.
- https://idl.cs.washington.edu/files/2017-VegaLite-InfoVis.pdf: seen in search results. Paper text on selections and overview plus detail.
- https://dl.acm.org/doi/10.1145/1456650.1456652: search result only. Paywalled ACM record.
- https://psycnet.apa.org/record/1999-11924-001: search result only. APA record.
- https://dl.acm.org/doi/10.1145/22627.22342: search result only. Furnas ACM record.
- https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf is also listed as fetched; no separate search-only copy is used.
- https://api.github.com/repos/tsantalis/RefactoringMiner: fetched earlier. Creation date 2015, 519 stars and MIT.
- https://github.com/tsantalis/RefactoringMiner/blob/master/documentation/accuracy.md: search result only. RefactoringMiner 2.0 citation and benchmarks.
- https://github.com/tsantalis/RefactoringMiner/blob/master/documentation/how-to.md: seen in search result. CLI and distZip instructions.
- https://crates.io/crates/difftastic: search result only. Crate listing.
- https://forum.graphviz.org/t/the-history-of-graphviz/765: search result only. 1991 history claim, not used as a date in this file.
- https://pypi.org/project/yprov4dv: search result only. Package listing and W3C PROV mention, not used as a claim in this file.
- https://www.sciencedirect.com/science/article/pii/S2352711026003134: search result only. Publisher version, blocked by login redirect.
- https://atif.harborframework.com/llms-full.txt: seen in search results. Not used directly.
- https://docs.ag-ui.com/llms-full.txt and https://docs.openhands.dev/llms-full.txt: fetched as redirect targets. Only AG-UI content was used; OpenHands was not used.

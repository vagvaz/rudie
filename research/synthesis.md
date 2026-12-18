# Synthesis: gaps and candidate views for rudie

This file reconciles the four research notes in this directory and turns their gaps into candidate visualizations. Every claim here points back to a note item that cites a primary source. The orchestrator spot-checked the primary sources behind the highest-value claims in [code-change-tools.md](code-change-tools.md), [deterministic-building-blocks.md](deterministic-building-blocks.md) and [agent-work-visualization.md](agent-work-visualization.md), and behind Rasoi in [code-change-papers.md](code-change-papers.md). Nine items in the papers note are marked "search result only" inside that file, so treat their study numbers as weaker.

## What the evidence converges on

- The repeated shape of a good change view is overview plus drill-down: a map, timeline, graph or layer list that opens into a diff or a single step. mapdiff, Mantish, AgentStepper, AGDebugger, ChangePrism, Rasoi and CodeRabbit Explain all follow it. Small controlled studies support the shape: AgentStepper raised bug identification from 17% to 60% with 12 participants, CodeCity raised correctness by 24.26% with 41 subjects, and AGDebugger's overview was rated 4.1 of 5 by 14 participants.
- Better understanding can cost time. InView's within-subject study with 12 developers found higher dependency detection but longer review time, significantly on one of two pull requests (10.4 versus 5.6 minutes, p = 0.04). EvoStreets with 34 participants found no advantage for 2.5D or VR over flat views. Novel encodings are not automatically better.
- Models are weak exactly where a summary view would trust them. The best long-context model scored 11% on TRAIL trace debugging, the best failure attribution method found the decisive step 14.2% of the time, and agent-written pull request text misdescribes work: 1.7% of 23,247 agentic pull requests had high message-code inconsistency, and those were accepted at 28.3% versus 80.0%. This makes rudie's determinism constraint evidence-based rather than stylistic.
- The deterministic base layers are mature: git rename and copy detection, tree-sitter parsing, Difftastic, GumTree, and RefactoringMiner, whose AST diff was best in 7 of 8 quality dimensions on a benchmark of 988 commits (TOSEM 2025; numbers read from the abstract only). What is missing is the join between these layers and an agent trace.
- No open trace schema from a coding agent covers file changes. ATIF's `file_write` action is the only surveyed schema with path, operation, unified diff, line counts and SHA-256 digests, and its v2.0 is a working draft. OpenTelemetry GenAI and OpenInference carry spans, tokens and cost but no file-change object. Claude Code states its JSONL transcript format is internal and unstable.
- Nothing found joins trace, deterministic change analysis and a multi-level overview into one reproducible artifact. AgentStepper is closest but requires instrumenting the agent and writes its event summaries with a model. Rasoi gives multi-level structural diffs of agent edits but the snapshots are written by the agent. The rest are commercial, model-dependent, or interactive platform views rather than shareable artifacts.

## Defaults chosen for the experiment

Reversible choices, stated so they can be argued with:

- Input: a normalized event file in ATIF style (canonical actions, `file_write` carrying diff and digests) plus the repository's git state before and after the run. The trace is the source of truth, not the chat log.
- Analysis: git name-status and numstat first, then a structural diff where a parser exists, then a line-level fallback.
- Output: static, self-contained HTML built from inline data plus fixed Vega-Lite specifications, plus a Markdown summary computed from the same data. No server, no model at render time.
- Reproducibility: the artifact header records generator version, tool versions, input digests and specification hashes, following Sandve rules 3, 7 and 8. Byte-identical rendering is not confirmed for any renderer, so the pinned versions are the reproducibility contract, not the bytes.
- The AI's allowed role: choose which artifacts to feature and attach labels from a fixed taxonomy. Model output is stored as labeled claims beside the deterministic facts, never as the facts themselves.

## Candidate views

| View | Input | Levels | AI decision | Closest prior work |
| --- | --- | --- | --- | --- |
| Session spine | Trace events plus git state | Session, step, file, diff | None for data | AgentStepper, OpenHands viewer |
| Layered changeset | Diff plus structural analysis | Layers, file, diff | None | Mantish, CodeRabbit Explain, RefactorInsight |
| Structure drift | Parsed structure before and after | Architecture, file, symbol | None | Rasoi |
| Claim and evidence cards | Model text plus trace facts | Card, evidence | The claims themselves | AgentRx evidence log, PR-MCI study |
| Measured footer | Trace metrics | One level | None | Jules footer |

### Session spine

A horizontal timeline of the run. Each step is a band; steps that changed files are wider and colored by change type. Selecting a band opens the files it touched, and selecting a file opens the diff and the exact trace event. Computed entirely from the trace and git. AgentStepper has this shape but needs an instrumented agent and is an interactive debugger; the OpenHands viewer is deterministic but a flat list with no overview. The delta is a static artifact built from an open schema. Its first screen doubles as the quick overview level, with a computed footer: files touched, lines added and removed, tools used, steps, duration, tokens and cost. Jules shows such a footer and rudie can compute it rather than trust the agent's prose.

### Layered changeset

The diff classified into deterministic layers: renames and moves, refactorings, formatting, tests and docs, and behavioral logic. The overview shows one band per layer with its size; each band opens the affected diffs with the matching highlights. Mantish does this classification and is proprietary. CodeRabbit Explain shows numbered layers but writes the layer text with a model. RefactorInsight folds refactorings but only inside IntelliJ for Java and Kotlin. The delta is an open, static, versioned implementation that works per language where a parser exists and degrades to line-level elsewhere.

### Structure drift

Rasoi's idea made deterministic: extract the structure graph before and after the run with the same parser (imports, symbols, cross-file moves from RefactoringMiner, or dependency-cruiser's module graph), diff the two graphs, and render added, removed and changed nodes and edges at several abstraction levels. Rasoi's snapshots are written by the coding agent, which is exactly the dependence rudie wants to avoid. The cost is language coverage and the loss of intent: a deterministic graph knows what moved, not why.

### Claim and evidence cards

Wherever a model has written text about the run (commit message, pull request description, a step reason such as ATIF's `reason` field, an end-of-session summary), show the claim beside the deterministic facts that check it: files claimed versus files touched, tests claimed versus tests run, scope claimed versus diff extent. The PR inconsistency study is direct evidence that this pairing is needed, and AgentRx shows the pattern of an auditable evidence log behind a model judgment. This is also where the user's "AI decides which artifacts" fits: a model can propose featured views or risky files, and the proposal is rendered as a labeled, checkable suggestion over the deterministic views.

## Next step

Build the session spine end to end on one real session from this workspace: an exporter to a normalized event file, the deterministic analytics, the Vega-Lite artifact, and a regeneration check that reruns the pipeline and compares outputs. Judge the overview level before building the other views.

## Open questions

- Which agent session traces are the first input? OpenCode or T3 sessions in this workspace, Claude Code JSONL, or an external harness.
- Which language does the structural layer target first? RefactoringMiner covers Java, Python, Kotlin, TypeScript, JavaScript, C/C++ and C#. Difftastic covers about 30 languages with coarser output.

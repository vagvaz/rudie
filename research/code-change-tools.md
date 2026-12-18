# Code change visualization tools

This file covers tools and products, open source and commercial, that show code changes in a form other than a plain line diff. It looks at structural and syntax-aware diffs, refactoring-aware review tools, commit history and code review interfaces, repository and dependency maps, and tools that present a changeset at more than one level of detail. Papers are included only when they describe a tool. Every item was checked against the project repository, package metadata, or official documentation on 2026-12-18.

## Summary

- The core of deterministic, open-source change visualization is the syntax-aware diff. GumTree, RefactoringMiner, difftastic, sem-jiff, smartdiff, SemanticDiff, mapdiff and nbdime all compute their output from parsed source or structured files without a model.
- RefactoringMiner is the most complete package for rudie's question. It detects refactorings, builds an AST diff at commit or pull request level, lists moved code across files, and is MIT licensed. RefactorInsight packages the same analysis into an IntelliJ review view.
- More than one level of detail appears in four repeated patterns: a zoomable code map from repository to function (mapdiff, SemanticDiff, VizDev), a list of change groups or layers that opens into a diff (CodeRabbit Explain, Mantish, RefactorInsight), a history or graph that opens into a file or line (GitLens, CodeSovel, Sourcetrail), and diagrams that link back to source (Whiteboard).
- AI is usually a separate layer on top of a deterministic analysis. Mantish, sem-jiff, smartdiff, VizDev and GitLens keep their structural or graph computation local and deterministic and attach a model only for triage, tie-breaking or summaries. CodeRabbit Explain and Whiteboard rely on models for their prose or agent-drawn diagrams.
- The newest tools from 2025 and 2026 are small projects. mapdiff has 3 GitHub stars, SemanticDiff 5, smartdiff 7, sem-jiff 30 and Whiteboard 3,672. Only the older diff tools and RefactoringMiner have both large adoption and published evaluation.
- Non-code changesets are a distinct gap filled by only a few tools. nbdime diffs notebooks as notebooks, while Mantish adds structural previews for YAML, JSON, CSV, Markdown and SVG.
- Independent evidence that a reader understands a change faster with these views is missing. The evidence found is paper benchmarks, GitHub stars, vendor claims and vendor-run accuracy tests.

## Comparison table

| Name | Year | Input data | More than one level of detail | Computed deterministically | AI involved |
| --- | --- | --- | --- | --- | --- |
| GumTree | 2014 | Two source files, parsed to ASTs | No | Yes | None |
| RefactoringMiner | 2025 | Git commit, pull request, range, or file contents | Yes | Yes | Optional, via MCP server |
| difftastic | 2018 | Two files or a git diff, parsed with tree-sitter | No | Yes | None |
| delta | 2019 | Unified diff and git output | No | Yes | None |
| nbdime | 2015 | Two Jupyter notebooks, structured as JSON | Yes, terminal and rendered web views | Yes | None |
| RefactorInsight | 2021 | Git commit or pull request diff, Java and Kotlin | Yes | Yes | None |
| CodeShovel | 2021 | Git history and a chosen Java method | Yes | Yes | None |
| sem-jiff | 2026 | Two sides of a diff, tree-sitter syntax trees | No | Yes, optional model for uncertain cases | Optional |
| smartdiff | 2025 | Two files or directories, ASTs | Yes | Yes, heuristic classifiers | Optional, via MCP server |
| mapdiff | 2026 | Git range or PR, indexed references | Yes | Yes | None |
| SemanticDiff | 2026 | Git worktree, staged, branch or range diff, Roslyn for C# | Yes | Yes | None |
| Mantish | 2026 | Pull request or local diff, per-language parsers | Yes | Yes, rule-based classifier | Optional, user's own agent |
| CodeRabbit Explain | 2026 | Pull request diff | Yes | Grouping mechanism not confirmed | Required for summaries and findings |
| Whiteboard | 2026 | Agent trace, local checkout, diff | Yes | Semantic diff is AST-based, diagrams are agent-drawn | Required for diagrams |
| GitLens | 2016 | Git history, refs, blame, working changes | Yes | Yes, core views | Optional, Pro AI features |
| Sourcetrail | 2015 | Source code, through language indexers | Partial, graph and source panes | Yes | None |
| dependency-cruiser | 2016 | JavaScript and TypeScript imports and files | No | Yes | None |
| CodeScene | Not confirmed | Git history and commit metadata | Yes | Yes, formula-based metrics | None described for change coupling |
| VizDev | Not confirmed | Source code, through a local Rust analysis engine | Yes | Yes, maps and graphs | Optional, agent integrations |

## Items

### GumTree (2014, both)

- Source: https://github.com/GumTreeDiff/gumtree, https://api.github.com/repos/GumTreeDiff/gumtree
- What it shows: The input is two versions of a source file. GumTree parses both into abstract syntax trees and outputs an edit script and a tree-level diff, matching nodes and statements rather than lines. Supported languages listed in the README are C, Java, JavaScript, Python, R and Ruby. It is an open-source Java tool under LGPL-3.0.
- Levels of detail: Single level. A reader inspects the matched tree nodes and the resulting edit actions; there is no overview layer or zoomable map.
- How it is computed: Deterministic tree matching over ASTs, the GumTree algorithm from the ASE 2014 paper. No model is involved. The README cites a 2024 ICSE follow-up on scalability.
- AI involvement: None.
- Evidence of usefulness: 1,342 GitHub stars on 2026-12-18. It is widely cited as an AST differencing baseline, including in the 2025 RefactoringMiner paper. No controlled user study was confirmed.
- Relevance to rudie: GumTree is the reference implementation for "what changed in the syntax tree" and a natural deterministic building block for a structural diff artifact.
- Verification: fetched primary source

### RefactoringMiner (2025, both)

- Source: https://github.com/tsantalis/RefactoringMiner, https://api.github.com/repos/tsantalis/RefactoringMiner, https://dl.acm.org/doi/full/10.1145/3696002
- What it shows: The input is a commit, pull request, commit range, pair of directories, or file contents. It detects refactorings across Java, Kotlin, Python, TypeScript, JavaScript, C/C++ and C#, and since version 3.0 generates an AST diff with a browser view. The view lists detected refactorings with links, tooltips on changed code, code moved between files, a single-page diff similar to GitHub, and embeds GitHub review comments. The repository lists 40 Fowler refactoring types, 62 API change types, 8 migration types and 9 test-specific types. It is MIT licensed and open source.
- Levels of detail: Yes. The WebDiff page starts with the changed-file list and refactoring list, then opens into per-file AST diffs and line or node mappings. The user can generate a diff for any pair of changed files on demand.
- How it is computed: Deterministic statement mapping and rule-based refactoring detection feed an AST diff algorithm. The MCP documentation states that the server does not run an external LLM and that detected refactorings are not proof of behavior preservation.
- AI involvement: Optional. The analysis is deterministic. A local MCP server exposes detection and WebDiff launch to coding agents, and the repository includes a Claude skill for review workflows.
- Evidence of usefulness: 519 GitHub stars on 2026-12-18. The TOSEM 2025 paper evaluated the tool on a benchmark of 800 bug-fixing commits from Defects4J and 188 refactoring commits and reported the best result in seven of eight diff quality dimensions, with execution time ranked fourth of six tools. RefactorInsight and a Chrome extension use it.
- Relevance to rudie: Strong fit. It separates noise from real change and supports cross-file moves, which is the high-level summary rudie needs, while preserving mapping-level evidence for detail.
- Verification: fetched primary source

### difftastic (2018, tool)

- Source: https://github.com/Wilfred/difftastic, https://api.github.com/repos/Wilfred/difftastic
- What it shows: The input is two files or a git diff. Difftastic parses both versions with tree-sitter and highlights which syntax nodes changed, in side-by-side display with syntax highlighting. It supports over 30 languages and falls back to a line diff on parse errors. It is MIT licensed and open source.
- Levels of detail: Single level. The diff is shown in context, with unchanged regions collapsed, but there is no repository map or grouped summary.
- How it is computed: Deterministic structural diff using tree-sitter and a graph search described in the manual as a Dijkstra-style search. Output is for reading, not for applying as a patch.
- AI involvement: None.
- Evidence of usefulness: 26,401 GitHub stars on 2026-12-18. The manual notes poor scaling on files with many changes. No user study was confirmed.
- Relevance to rudie: It is a mature, reproducible structural diff engine and a strong default for line-level detail, but it does not provide the overview layer rudie wants.
- Verification: fetched primary source

### delta (2019, tool)

- Source: https://github.com/dandavison/delta, https://api.github.com/repos/dandavison/delta
- What it shows: Delta is a syntax-highlighting pager for git diff, log, show, blame and grep output. It renders side-by-side or unified diffs with line numbers, word-level change highlighting, file folding, merge conflict views, and links to hosting providers. It is MIT licensed and open source.
- Levels of detail: Single level. `n` and `N` move between files and hunks, and files can be folded, but the view does not group changes semantically.
- How it is computed: Deterministic rendering of existing unified diff text. Syntax highlighting comes from bundled language definitions, and navigation follows diff sections.
- AI involvement: None.
- Evidence of usefulness: 33,087 GitHub stars on 2026-12-18, the largest adoption in this file. No user study was confirmed.
- Relevance to rudie: Delta improves the plain diff's legibility but does not restructure a change. It is useful context for what a low-effort, deterministic detail view already achieves.
- Verification: fetched primary source

### nbdime (2015, tool)

- Source: https://github.com/jupyter/nbdime, https://api.github.com/repos/jupyter/nbdime
- What it shows: The input is two Jupyter notebooks stored as JSON. nbdime compares notebook structure instead of raw JSON lines. `nbdiff` gives a terminal-optimized diff, `nbdiff-web` opens a rendered web diff that shows images and outputs, and `nbshow` gives a single-notebook summary. It integrates with git as a diff and merge driver. The README states all code is under the revised BSD license and is open source.
- Levels of detail: Yes. A reader can use the concise terminal diff, the rendered web view with notebook outputs, or inspect a single notebook with `nbshow`. Detail is at cell and output level.
- How it is computed: Deterministic notebook-aware diff and merge. It understands notebook parts, elides base64 images in terminal output, renders image diffs in the web view, and auto-resolves conflicts on generated fields such as execution counts.
- AI involvement: None.
- Evidence of usefulness: 2,848 GitHub stars on 2026-12-18 and part of the Jupyter project. No user study was confirmed.
- Relevance to rudie: It shows how a format-aware diff can hide encoded noise and expose meaningful units, which is a useful model for non-code artifacts in a changeset.
- Verification: fetched primary source

### RefactorInsight (2021, both)

- Source: https://github.com/JetBrains-Research/RefactorInsight, https://api.github.com/repos/JetBrains-Research/RefactorInsight
- What it shows: RefactorInsight is an IntelliJ IDEA plugin for Java and Kotlin. It labels code diffs with detected refactorings, opens the corresponding diff on click, auto-folds refactorings, hides non-functional changes, lists refactorings in commits and pull requests, and shows a refactoring history tree for a method, class or attribute. It relies on RefactoringMiner and kotlinRMiner. It is MIT licensed and open source, and free on the JetBrains Marketplace.
- Levels of detail: Yes. A reader moves from the commit or pull request list to a diff with refactoring labels and folded blocks, then to an individual refactoring or a history tree for one object.
- How it is computed: Deterministic refactoring detection through RefactoringMiner and kotlinRMiner, matched to diff regions. Auto-folding currently covers Move Method, Pull Up or Push Down Method, Extract Method and Inline Method.
- AI involvement: None.
- Evidence of usefulness: 109 GitHub stars on 2026-12-18. An ASE 2021 paper is cited in the repository, and the plugin is published by JetBrains Research. No user study numbers were confirmed.
- Relevance to rudie: It is an existing example of "fold the refactorings, keep the functional change visible" inside an editor review flow.
- Verification: fetched primary source

### CodeShovel (2021, both)

- Source: https://github.com/ataraxie/codeshovel, https://api.github.com/repos/ataraxie/codeshovel
- What it shows: CodeShovel navigates the history of a single Java method across modifications, renames, moves between files and more complex refactorings. It offers a web UI, a REST service and a command-line jar. Each history entry carries commit data and a diff. It is MIT licensed and open source.
- Levels of detail: Yes. The UI begins with a method's history list and opens individual commits and diffs; the REST API returns the same history as structured data.
- How it is computed: Deterministic method tracking over the repository history, with research code from the Software Practices Lab at UBC. No model is involved.
- AI involvement: None.
- Evidence of usefulness: 42 GitHub stars on 2026-12-18. The ICSE 2021 paper is linked from the repository. No user study numbers were confirmed.
- Relevance to rudie: It offers a "follow one declaration through history" view that could complement a changeset-level overview with a focused evolution story.
- Verification: fetched primary source

### sem-jiff (2026, tool)

- Source: https://plannotator.ai/sem-jiff/, https://registry.npmjs.org/@plannotator/sem-jiff/latest, https://api.github.com/repos/plannotator/sem-jiff
- What it shows: The input is both sides of a code diff. sem-jiff reads them with tree-sitter and labels moves, renames, reformatting, extracted functions and inlined functions so a reviewer can skip structural noise. The vendor page lists 12 languages (TypeScript, TSX, JavaScript, Python, Go, Rust, Java, C#, PHP, Ruby, Kotlin, Swift) and says it powers the Sem tab in Plannotator's code review. Package metadata lists the license as MIT OR Apache-2.0, and the source repository is open.
- Levels of detail: Single level. It annotates the diff with labels; the surrounding Plannotator review interface provides navigation.
- How it is computed: A deterministic rule engine over tree-sitter syntax trees. The vendor page states that optional decision models, Jev by Typesafe and Clef, can be added to judge candidates the strict rules are unsure about.
- AI involvement: Optional. The base engine is deterministic. With Jev, a model is asked about uncertain candidates; Clef breaks ties.
- Evidence of usefulness: 30 GitHub stars on 2026-12-18. Vendor-published figures on 193 extracted or inlined function cases report 127 found (66%) with the engine alone, 168 (87%) with Jev, and 171 (89%) with Jev and Clef, with 1, 5 and 5 wrong claims respectively. These are vendor tests, not an independent study.
- Relevance to rudie: It is a current, narrow example of keeping classification deterministic and using AI only as an optional fallback on uncertain cases.
- Verification: fetched primary source

### smartdiff (2025, tool)

- Source: https://github.com/opensensor/smartdiff, https://api.github.com/repos/opensensor/smartdiff
- What it shows: Smartdiff compares two files or directories using AST-level analysis for Java, Python, JavaScript, C++ and C. It produces a summary view of functions sorted by change magnitude, a function-centric diff with similarity scores, a structure view and an interactive function graph. It has a CLI, web UI, REST API and MCP server. The project is AGPL-3.0-only with a commercial option.
- Levels of detail: Yes. The overview lists changed functions and statistics, then opens a specific function diff or a graph of function matches. Change types include modified, added, deleted, renamed and moved.
- How it is computed: A deterministic Rust engine using tree-sitter parsing, Zhang-Shasha tree edit distance and Hungarian algorithm matching, with heuristic refactoring pattern detection.
- AI involvement: Optional. The core analysis does not use a model. An MCP server exposes comparison and summary tools to AI agents.
- Evidence of usefulness: 7 GitHub stars on 2026-12-18. No evaluation or user study was found.
- Relevance to rudie: It demonstrates a summary-first function view and a graph of matched functions, but its low adoption means the behavior is unproven.
- Verification: fetched primary source

### mapdiff (2026, tool)

- Source: https://avgvi.github.io/mapdiff/, https://api.github.com/repos/avgvi/mapdiff
- What it shows: The input is a git range or pull request in Rust, Python, TypeScript or JavaScript. mapdiff opens a browser view where a change is shown as changed functions and types, with before and after side by side. Unchanged code that uses something changed is marked on the map. It also orders changes so that what is used comes before what uses it, and code before tests. It is MIT licensed and open source.
- Levels of detail: Yes. The repository map has four levels from directories down to the text of every function. The review view lists changes and opens one at a time, with `N` for next and `R` for read. Clicking an item shows who uses it and what it uses.
- How it is computed: Deterministic indexing and reference analysis. References by type are available when the language's indexer is installed.
- AI involvement: None.
- Evidence of usefulness: 3 GitHub stars on 2026-12-18. No evaluation or user study was found.
- Relevance to rudie: This is the closest current match to rudie's stated goal. It combines a zoomable repository map, a changeset map, and navigation from overview to function text.
- Verification: fetched primary source

### SemanticDiff (2026, tool)

- Source: https://github.com/wieslawsoltes/SemanticDiff, https://api.github.com/repos/wieslawsoltes/SemanticDiff
- What it shows: SemanticDiff is a desktop Git diff explorer that turns repository changes into an interactive graph. It covers worktree, unstaged, staged, branch and range scopes, shows changed files as nodes with status and inline change marks, and adds symbol graphs, semantic maps, blame tabs, a commit history timeline and a query canvas. C# is analyzed with Roslyn and XAML has a separate provider. It is MIT licensed and open source, built on .NET and Uno.
- Levels of detail: Yes. A reader starts from the diff graph or file tree, opens a symbol graph or semantic map, then opens a file diff or blame tab. Noise filtering and moved-code signals are shown as annotations.
- How it is computed: Deterministic Git commands, Roslyn semantic analysis and a syntax fallback, graph layout with MSAGL, and Skia rendering. The query canvas accepts a safe LINQ-like subset rather than arbitrary code.
- AI involvement: None found.
- Evidence of usefulness: 5 GitHub stars on 2026-12-18. No evaluation or user study was found.
- Relevance to rudie: It shows how to connect a changed-file graph to symbol-level relationships, though it is C#-centric and unproven.
- Verification: fetched primary source

### Mantish (2026, tool)

- Source: https://mantish.dev/, https://mantish.dev/features
- What it shows: Mantish is a commercial semantic diff and code review tool launching in 2026. It classifies a pull request or local diff into tags such as logic, tests, docs, formatting, renames, comments, imports and generated code, then folds the noise into groups that can be reopened. It also groups identical edits across files, shows moved, extracted and reordered code, offers a structure outline, a diagram of file references and a call-flow view. It adds structural previews for YAML, JSON, CSV, Markdown and SVG. The license and pricing are not published on the pages fetched; it is proprietary.
- Levels of detail: Yes. A reader can use the file list, tag grouping or agent triage list; open the structure outline; focus a declaration; then open the full line diff. A spotlight section surfaces chosen categories such as breaking changes or error handling.
- How it is computed: Deterministic static analysis over syntax trees, with per-language parsers and Roslyn for C#. The vendor states that classification does not use a model and that no model is run over the code.
- AI involvement: Optional. A user's own coding agent can sort files into review closely, skim or skip, and can draft review comments. The vendor says these are advice only and never posted automatically.
- Evidence of usefulness: The vendor reports that its definition and usage results matched language compilers for 99.8% of Go to Definition jumps and 99.3% of Find Usages results across 24.5 million answers in 64 repositories. No independent study or adoption data was found.
- Relevance to rudie: It provides a detailed design for deterministic folding, grouping and structural previews, which matches rudie's preference for reproducible artifacts.
- Verification: fetched primary source

### CodeRabbit Explain (2026, tool)

- Source: https://www.coderabbit.ai/blog/introducing-semantic-diff, https://docs.coderabbit.ai/explain, https://docs.coderabbit.ai/change-stack/reading-diffs
- What it shows: CodeRabbit Explain, formerly Change Stack, reorganizes a pull request into a stack of numbered layers. The review interface offers a semantic diff view alongside unified and split views. Semantic mode groups a change around the function, class or entity it touches, shows moved blocks as moves, and surfaces token-level edits inside a line. The product writes a plain-language summary for each range and can generate a diagram. Files without a usable semantic result fall back to the line diff. It is a proprietary hosted product.
- Levels of detail: Yes. The stack overview leads to a layer, then to a range or file diff, with inline comments anchored to lines. Semantic and line modes are toggled from the diff header.
- How it is computed: The semantic grouping and fallback are documented, but the implementation mechanism is not confirmed. The summaries, findings and diagrams are model-generated. The docs say summaries and findings attach to source spans and can be compared across review runs.
- AI involvement: Required for the plain-language summaries, findings and diagrams. Membership of semantic grouping in the model path is not confirmed.
- Evidence of usefulness: No independent study or adoption data was found. The vendor presents it as a response to large AI-authored pull requests and says it is in early access on the Pro+ plan.
- Relevance to rudie: It is a direct commercial example of the "numbered layers" overview, but its reliance on model-written summaries is the opposite of rudie's reproducibility goal.
- Verification: fetched primary source

### Whiteboard (2026, tool)

- Source: https://github.com/devdotfast/whiteboard, https://api.github.com/repos/devdotfast/whiteboard
- What it shows: Whiteboard is an open-source desktop canvas where a coding agent draws diagrams of its work. Examples include sequence diagrams, entity relationship diagrams, call trees and quotes from the agent trace. Clicking a diagram element jumps to the underlying code. The repository also describes a semantic, AST-aware diff viewer written in Rust, with defaults that collapse tests and documentation and summarize large added functions as pseudocode. It is MIT licensed and plugs into Claude Code, Codex and other agents.
- Levels of detail: Yes. A reader starts at the agent-drawn diagram or summary, then follows a visual element to the code or semantic diff.
- How it is computed: The agent produces the canvas diagrams through an SDK. The repository describes the semantic diff viewer as AST-aware and extensible with WASM plugins; whether pseudocode summaries use a model or a heuristic is not confirmed.
- AI involvement: Required for the agent-drawn diagrams. The semantic diff viewer is described as a deterministic analysis component, but the full pipeline depends on a coding agent.
- Evidence of usefulness: 3,672 GitHub stars on 2026-12-18. No controlled study was found.
- Relevance to rudie: It is the clearest example of a diagram-first overview linked to code, and it shows both the appeal and the AI dependency that rudie wants to limit.
- Verification: fetched primary source

### GitLens (2016, tool)

- Source: https://github.com/gitkraken/vscode-gitlens, https://api.github.com/repos/gitkraken/vscode-gitlens
- What it shows: GitLens is a VS Code extension for git history and review. Its Commit Graph shows branches, worktrees, pull requests, stashes and working changes with live state. Visual History shows a timeline of file changes, and experimental Files and Commits Treemaps size blocks by file and color them by type or amount of change. It also provides line blame, file annotations, hunk and line history, side-by-side comparison, and review of pull requests in place. The repository is open core: MIT for most files, with a separate non-open license for `plus` directories.
- Levels of detail: Yes. A reader can start at the commit graph or treemap, narrow to a file or branch, then open blame, compare changes, or a single line.
- How it is computed: Deterministic Git commands and repository indexing for the core visualizations. Agent sessions, PR review and AI features are Pro additions.
- AI involvement: Optional. Pro features include AI-generated change explanations, commit messages, changelogs, conflict resolution and review.
- Evidence of usefulness: 9,992 GitHub stars on 2026-12-18. The README says the extension has been installed more than 51 million times. No independent user study was found.
- Relevance to rudie: It is a mature editor-native model for moving from repository history to a line, and its treemaps show change size spatially.
- Verification: fetched primary source

### Sourcetrail (2015, tool)

- Source: https://github.com/CoatiSoftware/Sourcetrail, https://api.github.com/repos/CoatiSoftware/Sourcetrail
- What it shows: Sourcetrail is an offline, interactive source explorer. It builds a graph of files, classes, functions and references for C, C++, Java and Python, and shows the selected node with its source. It is GPL-3.0 licensed and open source. The project was archived in 2021.
- Levels of detail: Partial. The graph and source are shown in side-by-side panes, and a reader can zoom through the graph or jump to a definition. There is no changeset or diff layer.
- How it is computed: Deterministic language indexers produce a graph database that the UI queries. No model is involved.
- AI involvement: None.
- Evidence of usefulness: 16,441 GitHub stars on 2026-12-18. Archived by its authors in 2021.
- Relevance to rudie: It is a reference for a whole-repository dependency map and fast source navigation, not for change visualization.
- Verification: fetched primary source

### dependency-cruiser (2016, tool)

- Source: https://github.com/sverweij/dependency-cruiser, https://api.github.com/repos/sverweij/dependency-cruiser
- What it shows: The input is a JavaScript, TypeScript, CoffeeScript or LiveScript project. dependency-cruiser parses imports, validates dependency rules, and emits graphs as dot, mermaid, html, json or csv. It reports violations in text and graphics. It is MIT licensed and open source.
- Levels of detail: No. It produces one dependency graph at a chosen scope; it does not compare versions of that graph.
- How it is computed: Deterministic module resolution and parsing, with user-written rules for allowed and forbidden dependencies. No model is involved.
- AI involvement: None.
- Evidence of usefulness: 7,543 GitHub stars on 2026-12-18. No user study was confirmed.
- Relevance to rudie: It is a deterministic data source for "what depends on what" after a change, though a diff-aware wrapper would be needed to compare before and after.
- Verification: fetched primary source

### CodeScene (year not confirmed, tool)

- Source: https://docs.enterprise.codescene.io/versions/6.1.0/guides/technical/change-coupling.html, https://codescene.com/
- What it shows: CodeScene's change coupling analysis reads git history and commit metadata. Two modules are considered coupled when they change in the same commit, are modified by the same programmer in a period, or share a ticket ID in commit messages. The output is a hierarchical graph of coupled modules, colored by whether coupling grows, shrinks or stays stable, with overlays for architecture components and team boundaries. It also provides X-Ray views and hotspots. The product is proprietary and commercial.
- Levels of detail: Yes. The view moves from a hierarchical coupling graph to X-Ray of a cluster and then to the code. Hotspots and change coupling are separate analyses.
- How it is computed: Deterministic metrics over version history, with configurable thresholds for changeset size. The change-coupling documentation does not describe a model.
- AI involvement: None described for change coupling or hotspots. The company's current homepage positions the product around AI-era governance, but that is separate from these analyses.
- Evidence of usefulness: The documentation says change coupling is an advanced analysis used less often than hotspots. The homepage quotes customer outcomes, which are vendor claims; no independent study was found.
- Relevance to rudie: It shows how commit history alone yields a logical dependency map, which could add an "impact over time" view without parsing code.
- Verification: fetched primary source

### VizDev (year not confirmed, tool)

- Source: https://www.vizdev.com/
- What it shows: VizDev builds a source-grounded knowledge graph of a codebase and turns it into interactive maps. It offers file maps, source-to-sink call paths, control-flow graphs, coverage and metadata overlays, and "interactive visual code diffs" for inspecting what changed and its impact. It runs locally in an IDE or CLI and is in closed beta. The license is not published on the page; the product is proprietary.
- Levels of detail: Yes. A reader moves from a repository map to a file map or one function's control flow, then jumps to the definition or call site in source.
- How it is computed: A local analysis engine written in Rust, with third-party analyzers able to extend language support. The page states that no AI or internet is required for the maps.
- AI involvement: Optional. The analysis is deterministic; agent integrations let Claude Code, Codex, OpenCode and other agents exchange context and annotations with the same graph.
- Evidence of usefulness: Closed beta, with no adoption numbers or study found.
- Relevance to rudie: Its visual code diff is tied to a source-grounded graph, which is the right shape for an overview-to-source workflow. Maturity and licensing remain unconfirmed.
- Verification: fetched primary source

## Gaps

- No item measures a reader's ability to move from an overview to a specific line. Evidence is limited to paper benchmarks, GitHub stars, vendor tests or vendor claims.
- No open-source tool was found that records which AI decision produced a grouping, label or summary, with provenance a reader can verify. CodeRabbit and Whiteboard use model output without published decision records.
- No tool compares a structural diff, a code map and a layered stack view on the same changeset with users, so the best visual encoding for rudie is untested.
- No open-source package was found that combines refactoring-aware AST diff, a call graph and a zoomable code map in one artifact. RefactoringMiner, mapdiff and dependency-cruiser cover separate pieces.
- Licenses and adoption data are missing for several commercial entries. Mantish, CodeScene and VizDev do not publish open-source licenses, and the three have no independent usage evidence in this file.
- The scope excluded agent trace and session visualization, which was assigned to another research lane. Whiteboard's diagram view crosses into that area and is included only because its diagrams link directly to code changes.

## Sources

All URLs accessed 2026-12-18.

- https://github.com/tsantalis/RefactoringMiner: fetched.
- https://api.github.com/repos/tsantalis/RefactoringMiner: fetched, license and stars.
- https://dl.acm.org/doi/full/10.1145/3696002: search result only, abstract and evaluation counts.
- https://github.com/GumTreeDiff/gumtree: fetched.
- https://api.github.com/repos/GumTreeDiff/gumtree: fetched, license and stars.
- https://github.com/Wilfred/difftastic: fetched.
- https://api.github.com/repos/Wilfred/difftastic: fetched, license and stars.
- https://github.com/dandavison/delta: fetched.
- https://api.github.com/repos/dandavison/delta: fetched, license and stars.
- https://github.com/jupyter/nbdime: fetched.
- https://api.github.com/repos/jupyter/nbdime: fetched, stars.
- https://nbdime.readthedocs.io/en/stable/: search result only, content-aware notebook diff description.
- https://github.com/JetBrains-Research/RefactorInsight: fetched.
- https://api.github.com/repos/JetBrains-Research/RefactorInsight: fetched, license and stars.
- https://github.com/ataraxie/codeshovel: fetched.
- https://api.github.com/repos/ataraxie/codeshovel: fetched, license and stars.
- https://plannotator.ai/sem-jiff/: fetched.
- https://registry.npmjs.org/@plannotator/sem-jiff/latest: fetched, license and package metadata.
- https://api.github.com/repos/plannotator/sem-jiff: fetched, stars.
- https://github.com/opensensor/smartdiff: fetched.
- https://api.github.com/repos/opensensor/smartdiff: fetched, license and stars.
- https://avgvi.github.io/mapdiff/: fetched.
- https://api.github.com/repos/avgvi/mapdiff: fetched, license and stars.
- https://github.com/wieslawsoltes/SemanticDiff: fetched.
- https://api.github.com/repos/wieslawsoltes/SemanticDiff: fetched, license and stars.
- https://mantish.dev/: fetched.
- https://mantish.dev/features: fetched.
- https://www.coderabbit.ai/blog/introducing-semantic-diff: fetched, publication date 2026-05-21.
- https://docs.coderabbit.ai/change-stack/reading-diffs: fetched, redirected to the documentation index.
- https://docs.coderabbit.ai/explain: fetched, redirected to the documentation index.
- https://docs.coderabbit.ai/change-stack: search result only.
- https://github.com/devdotfast/whiteboard: fetched.
- https://api.github.com/repos/devdotfast/whiteboard: fetched, license and stars.
- https://github.com/gitkraken/vscode-gitlens: fetched.
- https://api.github.com/repos/gitkraken/vscode-gitlens: fetched, license and stars.
- https://github.com/CoatiSoftware/Sourcetrail: fetched.
- https://api.github.com/repos/CoatiSoftware/Sourcetrail: fetched, license and stars.
- https://github.com/sverweij/dependency-cruiser: fetched.
- https://api.github.com/repos/sverweij/dependency-cruiser: fetched, license and stars.
- https://docs.enterprise.codescene.io/versions/6.1.0/guides/technical/change-coupling.html: fetched.
- https://codescene.com/: fetched.
- https://www.vizdev.com/: fetched.
- https://graphite.com/: fetched, consulted but not included as an item.
- https://graphite.dev/: search result only, redirected to graphite.com.

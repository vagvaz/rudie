# Papers on visualizing code changes

This file surveys peer-reviewed papers and preprints about visualizing code changes and how readers understand them. It covers diff and changeset views, commit and history exploration, refactoring and move detection shown to a reader, code churn and hotspots, visualization built on version-control history, and systematic literature reviews. Seminal work from 1992 and 2011 is included where later systems build on it. Every item was checked against a primary paper page, publisher page, or PDF on 2026-12-18, and the verification field says whether the source was fetched or seen only in search results.

## Summary

- Two families recur. Change-centric views sit on a diff or pull request and add structure (RefactorInsight, ChangeViz, ReviewVis, InView, ChangePrism, Rasoi). History-centric views show a repository or its evolution as a space or matrix (Seesoft, CodeCity, TeamWATCH, EvoStreets, churn heatmaps).
- More than one level of detail is common, but usually there are only two layers: an overview of the change set or repository, then the exact diff or source line. Rasoi and ChangePrism state this two-level design explicitly.
- Deterministic computation dominates. Nearly every item computes from git history, syntax trees, static analysis, call graphs, or metrics without a model. Rasoi is the clear exception: its architecture snapshots are written by the coding agent, and only the version diff and rendering are deterministic.
- Controlled task studies are few and their results are mixed. CodeCity increased correctness and cut time, InView improved dependency detection but made review slower, and the EvoStreets experiment found no advantage for 2.5D or VR over orthographic views.
- Perception studies are more common than task experiments. ReviewVis, ChangeViz, CHID and Rasoi rely on interviews, surveys, or a probe deployment. RefactorInsight, ChangePrism, the 2024 software city review paper and the 2018 commit animation idea report no user evaluation.
- Evidence about agent-authored changes is nearly absent. Rasoi is the only item that studies visual diffs of coding-agent edits, and it is a one-week probe with 12 developers, not a controlled comparison.
- The reviews (2013, 2020, 2022, 2026) agree that empirical validation is thin and that most tools are validated without external participants.

## Comparison table

| Name | Year | Input data | More than one level of detail | Computed deterministically | AI involved |
| --- | --- | --- | --- | --- | --- |
| Seesoft | 1992 | Version-control, static and dynamic line statistics | Yes, columns to code windows | Yes, color mapping | None |
| CodeCity | 2011 | Object-oriented source model and metrics | Yes, city to building to source | Yes, metric mapping and layout | None |
| Software evolution visualization mapping study | 2013 | Published SEV papers | Not applicable, review | Not applicable, review | None |
| Churn and test heatmaps | 2013 | VCS churn, test results, financial data | Partial, heatmap plus line plots | Yes, aggregation and correlation | None |
| TeamWATCH | 2014 | SVN revision history | Yes, 3D city to file and revision | Yes, layout heuristic | None |
| EvoStreets experiment | 2019 | Versioned software structure and metrics | Yes, city to node and edge | Yes, metric mapping and layout | None |
| Modern software visualization SLR | 2020 | 1440 entries, 105 selected papers | Not applicable, review | Not applicable, review | None |
| Multi-view code-smell evolution | 2020 | Versions of a Java system, smell detection | Yes, coordinated views | Yes, rule-based detection and mapping | None |
| CodeShovel | 2021 | Git history of a Java method | Yes, history list to commit diff | Yes, similarity matching | None |
| RefactorInsight | 2021 | Git commits and PRs, Java and Kotlin | Yes, commit list to smart diff | Yes, RefactoringMiner | None |
| ChangeViz | 2021 | GitHub pull request and method calls | Partial, diff to definitions and uses | Yes, static analysis | None |
| Provenance for architecture evolution review | 2022 | 35 papers and provenance tools | Not applicable, review | Not applicable, review | None |
| ReviewVis | 2023 | Merge request diff, static dependencies | Yes, graph to code entity | Yes, static analysis | None |
| Using Animations to Understand Commits | 2024 | Commit file changes and line counts | Yes, animation to source or diff | Yes, line-count mapping | None |
| Software city review with static and dynamic data | 2024 | PR change, static and dynamic analysis | Yes, city to building to use case | Yes, analysis mapping | None |
| CHID change impact analysis | 2025 | PR diff, call graph, history | Partial, PR score with metrics | Yes, static analysis and formula | None |
| RefactoringMiner AST diff benchmark | 2025 | 800 bug-fix and 188 refactoring commits | Partial, refactorings to node mappings | Yes | None |
| ChangePrism | 2025 | Git history and change types | Yes, overview across commits to detailed view | Mechanism not confirmed | None described |
| Rasoi | 2026 | C4 snapshots of a codebase after agent edits | Yes, C4 levels and version diffs | Diff and rendering only; snapshots are model output | Required for snapshots |
| Program comprehension visualization SLR | 2026 | Recent software visualization tools | Not applicable, review | Not applicable, review | None |
| InView | 2026 | Pull request diff and static dependency analysis | Yes, diff, log, dependency graph | Yes, static analysis | None |

## Items

### Seesoft (1992, paper)

- Source: https://www.cs.kent.edu/~jmaletic/cs63903/papers/Eick92.pdf
- What it shows: Seesoft displays source files as columns and each line of code as a thin row. Color encodes a line statistic such as the date the line was created, the programmer, or whether it is a bug fix. In the line-age example, the newest lines are red and the oldest are blue on a rainbow scale. Column height shows file size, and the screen can hold up to 50,000 lines. Reading windows and virtual magnifying boxes open the actual code text.
- Levels of detail: Yes. A reader sees the whole project as colored columns, activates or deactivates statistic values through the color map, and then opens reading windows on selected regions.
- How it is computed: A deterministic mapping from line-level records in version-control systems, static analyzers and profilers to row color and position. The paper describes shell scripts and the S language for data preparation on Silicon Graphics workstations.
- AI involvement: None.
- Evidence of usefulness: No controlled user study. Section VI reports field experiences and preliminary reactions at AT&T, including a developer who spotted a missed edit in a port and a manager who used change history to assign ownership. The paper calls these experiences limited.
- Relevance to rudie: This is the original line-age column view and the ancestor of every churn or age overlay. It shows that one color scale over a full repository gives an overview while selection opens exact lines.
- Verification: fetched primary source

### Software systems as cities, CodeCity (2011, paper)

- Source: https://dl.acm.org/doi/10.1145/1985793.1985868, https://www.inf.usi.ch/lanza/PUBS/M/Wett2010a.pdf
- What it shows: CodeCity renders an object-oriented system as a 3D city. Classes are buildings whose height and width encode metrics such as number of methods and attributes, and packages are districts. Color encodes further metrics. The paper reports a controlled experiment on program comprehension tasks over a medium and a large Java system.
- Levels of detail: Yes. The reader starts at the city and district level, zooms to a building or class, and inspects its properties and source. The experiment used FindBugs and Azureus as the two systems.
- How it is computed: A deterministic mapping from a FAMIX source model and metric values to city geometry and color. No model is involved.
- AI involvement: None.
- Evidence of usefulness: Between-subjects controlled experiment with 41 subjects, 20 industry practitioners and 21 from academia, run in four locations across three countries. Against an Eclipse plus Excel baseline, CodeCity users showed a 24.26% increase in correctness and a 12.01% decrease in completion time, both statistically significant. The evolution views were excluded from the experiment.
- Relevance to rudie: It is the strongest controlled evidence that a spatial overview with size and color aids comprehension, and a reference for encoding change size as geometry.
- Verification: fetched primary source

### Software evolution visualization: a systematic mapping study (2013, paper)

- Source: https://sciencedirect.com/science/article/pii/S0950584913001298
- What it shows: A mapping study of software evolution visualization classified selected primary studies against nine research questions. It reports that the area is used mostly for change comprehension, change prediction and contribution analysis, and that empirical studies are widely lacking.
- Levels of detail: Not applicable. It is a review.
- How it is computed: Systematic mapping method following Kitchenham and Petersen guidelines.
- AI involvement: None.
- Evidence of usefulness: Systematic mapping study. The number of included primary studies is not confirmed in the material read.
- Relevance to rudie: Its reference list is a good starting point for older evolution views, and its finding of weak validation matches what this file observes.
- Verification: search result only

### Supporting software decision meetings: heatmaps for test and code measurements (2013, paper)

- Source: https://www.cse.chalmers.se/~feldt/publications/feldt_staron_2013_heatmaps_for_supporting_sw_decisions.pdf, https://dl.acm.org/doi/10.1109/SEAA.2013.61
- What it shows: The paper builds heatmaps of code churn per file per week together with test measurements and financial data for a space-borne embedded control system at RUAG Space. Rows are files or packages, columns are dates or weeks, and color intensity shows churn or test values. Statistical analysis quantified correlations, and the heatmaps were used to focus stakeholder attention.
- Levels of detail: Partial. A heatmap gives an overview of files and time periods, and line plots show financial trends. The paper does not describe an interactive drill-down from a cell to source code.
- How it is computed: Deterministic aggregation of version-control and test-rig data into a matrix, plus statistical correlation analysis. No model is involved.
- AI involvement: None.
- Evidence of usefulness: Industrial case study at RUAG Space. The study ran workshops with 3 to 5 engineers, managers and test leaders over several phases and two one-on-one interviews. No controlled experiment or sample of task outcomes is reported.
- Relevance to rudie: It shows a small, readable churn heatmap is enough to steer a discussion, which is a cheap deterministic overview artifact for rudie.
- Verification: fetched primary source

### Source code revision history visualization tools: do they work and what would it take to put them to work? (2014, paper)

- Source: http://ieeexplore.ieee.org/document/6810769
- What it shows: The paper presents TeamWATCH, a 3D city visualization of Subversion repositories. Files and folders are laid out as a city, a cylinder represents a file change in a revision, and color encodes the developer. The tool targets history awareness and conflict detection.
- Levels of detail: Yes. The city gives an overview of project history and activity, and individual cylinders open file, revision and developer details.
- How it is computed: A deterministic mapping from SVN history to a 3D scene with a layout heuristic. No model is involved.
- AI involvement: None.
- Evidence of usefulness: Two comparative controlled experiments. TeamWATCH users spent less time than users of the Subversion command line and TortoiseSVN to answer revision history questions. Reported means are 81.05% correctness, 65.91 seconds per question, and satisfaction 3.92 out of 5 against 3.47 and 3.0 for the two baselines. Subject counts are not confirmed. Surveys and interviews identified setup overhead and perceived visualization complexity as adoption barriers.
- Relevance to rudie: It gives controlled evidence that history visualization saves time, and it names the adoption barriers rudie would face.
- Verification: search result only

### Comparing the EvoStreets visualization technique in two- and three-dimensional environments (2019, paper)

- Source: https://see.uni-bremen.de/wp-content/uploads/2021/03/Comparing-the-EvoStreets-Visualization-Technique.pdf, https://store.computer.org/csdl/proceedings-article/icpc/2019/151900a231/1dlxFBW9YiY
- What it shows: EvoStreets is a city-metaphor technique that visualizes the hierarchical structure of a software system and hotspots across its evolution. The controlled experiment compares three environments: orthographic projection with keyboard and mouse, 2.5D projection with keyboard and mouse, and virtual reality with head-mounted displays and hand controllers. Participants analyzed Java systems for software clones.
- Levels of detail: Yes. Streets and buildings give a structural overview, and nodes and edges carry the clone and hotspot detail.
- How it is computed: Deterministic mapping from project structure and metrics to a street layout. No model is involved.
- AI involvement: None.
- Evidence of usefulness: Controlled experiment with 34 participants. The results did not support the assumptions that orthographic is slower, that 2.5D or VR improves correctness on edge tasks, or that 2.5D and VR differ from each other in time and correctness.
- Relevance to rudie: A warning that 3D and VR do not automatically improve understanding. A flat 2D overview may be enough.
- Verification: fetched primary source

### A systematic literature review of modern software visualization (2020, paper)

- Source: https://arxiv.org/abs/2003.00643, https://link.springer.com/article/10.1007/s12650-020-00647-w
- What it shows: The review analyzed 1440 entries from IEEE Xplore and the ACM Digital Library and selected 105 full papers published from 2013 to 2019. Papers are classified by the aspect of software they support (structure, behavior, evolution) and by engineering tasks, user roles, information visualization techniques and media.
- Levels of detail: Not applicable. It is a review.
- How it is computed: Systematic literature review method.
- AI involvement: None.
- Evidence of usefulness: Systematic literature review. It highlights research opportunities and helps match visualization types to development concerns.
- Relevance to rudie: Its evolution category and dimension list give a vocabulary for positioning rudie's artifacts, and its reference list is worth mining.
- Verification: fetched primary source

### Multi-view city-based approach for code-smell evolution visualisation (2020, paper)

- Source: https://onlinelibrary.wiley.com/doi/10.1049/iet-sen.2020.0010
- What it shows: A buildings-and-building-blocks metaphor visualizes the evolution of code smells across versions of an open-source Java system. It covers God Class, Long Method and Type Checking. Building height and color encode smell properties and evolution, and several views are generated from the framework.
- Levels of detail: Yes. Multiple coordinated views show an overall picture per version and finer detail at class and method level.
- How it is computed: Rule-based smell detection and deterministic visual mapping of metrics and versions. No model is involved.
- AI involvement: None.
- Evidence of usefulness: Controlled pilot experiment with 20 postgraduate students at the University of Bahrain, split into two groups. The group given the visualizations reached 86% correct answers against 43% for the group without them, and answered in less time.
- Relevance to rudie: It shows height and color can carry evolution of a quality property across versions and that a small controlled pilot is feasible.
- Verification: search result only

### CodeShovel (2021, both)

- Source: https://www.cs.ubc.ca/~rtholmes/papers/icse_2021_grund.pdf
- What it shows: CodeShovel constructs the history of a single Java method across renames, moves and refactorings. It offers a web interface, a command-line tool and a REST service, and lists commits with their diffs for the chosen method.
- Levels of detail: Yes. A reader starts with the method history list, then opens a commit and its diff.
- How it is computed: Deterministic similarity matching of method bodies across history. No model is involved.
- AI involvement: None.
- Evidence of usefulness: An initial survey of 42 professional developers (30 from industry, 12 from academia) found mismatches between existing history tools and developers' needs. A field study with 16 industrial developers produced 45 method histories, of which CodeShovel found the correct and complete history for 41 (91%). The paper also reports better results than FinerGit and IntelliJ or git log on its benchmark.
- Relevance to rudie: It shows that method-level history is a real developer need and that deterministic tracking over history is accurate enough to use.
- Verification: fetched primary source

### RefactorInsight (2021, both)

- Source: https://arxiv.org/abs/2108.11202
- What it shows: RefactorInsight is an IntelliJ IDEA plugin for Java and Kotlin that builds a smart diff. It auto-folds refactorings in the diff, shows a description and hints, lists refactorings in pull requests and commits, and shows the refactoring history of a method or class.
- Levels of detail: Yes. A reader moves from a commit or pull request list to a smart diff with folded refactorings, then to one refactoring or a method history tree.
- How it is computed: Deterministic refactoring detection through RefactoringMiner and kotlinRMiner, matched to diff regions. No model is involved.
- AI involvement: None.
- Evidence of usefulness: The paper evaluates commit processing time only, with a median below 0.2 seconds. No user study is reported.
- Relevance to rudie: It is an example of collapsing structural noise so the behavioral change stands out, built entirely from deterministic analysis.
- Verification: fetched primary source

### ChangeViz (2021, both)

- Source: https://www.computer.org/csdl/proceedings-article/vissoft/2021/314400a115/1yrHqD2F0cw
- What it shows: ChangeViz expands the GitHub pull request interface with two lateral bars that let a reviewer navigate to the definitions and uses of methods in the change set under review. It adds method call information to the existing diff view.
- Levels of detail: Partial. The diff stays the main view, and the bars link to definitions and uses in the surrounding code.
- How it is computed: Static analysis of method calls and dependencies in the change set. Deterministic, with no model involved.
- AI involvement: None.
- Evidence of usefulness: Evaluation through interviews with 8 developers and a survey with 12 participants. Based on the results the authors implemented the approach in a web tool, ChangeViz.
- Relevance to rudie: It shows that a small extension to an existing diff interface can add navigation without building a separate application.
- Verification: search result only

### Visualizing architectural evolution via provenance tracking: a systematic review (2022, paper)

- Source: https://par.nsf.gov/servlets/purl/10393905
- What it shows: A systematic review of how provenance tracking can record and visualize software architecture evolution. It analyzed a final selection of 35 papers and discusses the provenance tools Trrack, ProvViewer, VisTrails, InDiProv and GraphTrail.
- Levels of detail: Not applicable. It is a review of provenance and visualization approaches.
- How it is computed: Systematic review method. The paper reports limited information on architectural evolution monitored through provenance tracking.
- AI involvement: None.
- Evidence of usefulness: Systematic review of 35 papers.
- Relevance to rudie: It supports treating a change artifact as derivation history that can be traced, which matches rudie's reproducibility aim.
- Verification: fetched primary source

### Graph-based visualization of merge requests for code review, ReviewVis (2023, paper)

- Source: https://www.sciencedirect.com/science/article/pii/S0164121222001820
- What it shows: ReviewVis displays classes and methods in a review change set as nodes in a graph, with relations between them, to help reviewers understand and navigate the changes.
- Levels of detail: Yes. The graph is an overview of the change set, and a node opens the corresponding code entity and change.
- How it is computed: Static analysis of dependencies and calls in the merge request. Deterministic, with no model involved.
- AI involvement: None.
- Evidence of usefulness: An in-company study with 9 professional developers, an online survey with 37 participants, and a second survey with 31 participants focused on understanding the change set. Developers perceived that ReviewVis helps them navigate and understand the changes.
- Relevance to rudie: It is a concrete example of a change-set graph as the overview layer, with a link from each node to code.
- Verification: search result only

### Using animations to understand commits (2024, both)

- Source: https://www.inf.usi.ch/phd/armenc/publications/Armenti2024a.pdf
- What it shows: The paper presents animated bars for a commit. Each file version is a bar whose length is its line count, so bars grow and shrink as the animation moves through versions. Color mimics Git and GitHub change colors. Clicking a bar opens the raw file version or the GitHub diff. The approach is illustrated on JetUML commits.
- Levels of detail: Yes. A commit-level animation gives a quick summary across file versions, and a click opens the source or textual diff.
- How it is computed: Deterministic mapping from commit file line counts and change status to bar geometry and animation frames. No model is involved.
- AI involvement: None.
- Evidence of usefulness: A preliminary evaluation exposed animations to several developers and PhD students. The participant count is not confirmed. Feedback was positive, and the authors state that the anecdotal evidence is not enough and that a controlled experiment is future work.
- Relevance to rudie: A file-level animated summary that links to the diff, and a clear example of a built idea that still lacks controlled evidence.
- Verification: fetched primary source

### Visual integration of static and dynamic software analysis in code reviews via software city visualization (2024, paper)

- Source: https://ieeexplore.ieee.org/document/10794801, https://www.computer.org/csdl/proceedings-article/vissoft/2024/284800a144/22MbVq2GcTK
- What it shows: An in-progress web approach extends ExplorViz to combine static and dynamic analysis in software city visualizations for pull and merge requests. Reviewers see structural changes of the modified software in a city and can execute its use cases. The design links Git hosting services and issue trackers to the visualization.
- Levels of detail: Yes. A city gives a system overview, buildings and districts give structural detail, and dynamic use cases add behavior.
- How it is computed: Static and dynamic analysis mapped onto the city layout. Deterministic with no model involved.
- AI involvement: None.
- Evidence of usefulness: None found. The paper is an in-progress design and implementation report with a video.
- Relevance to rudie: It shows the current direction of embedding a change-aware city in the review workflow and automating data collection.
- Verification: search result only

### Enhanced code reviews using pull request based change impact analysis, CHID (2025, both)

- Source: https://link.springer.com/article/10.1007/s10664-024-10600-2, https://link.springer.com/content/pdf/10.1007/s10664-024-10600-2.pdf
- What it shows: The paper proposes pull-request-level change impact analysis that combines call-graph dependency analysis with history mining. It computes file metrics, an impact size based on PageRank, and an overall risk score for each pull request, and presents them in the tool CHID alongside the review.
- Levels of detail: Partial. A pull request gets an overall impact and risk summary with supporting file metrics and call dependencies.
- How it is computed: Static call-graph analysis, history mining, PageRank-style impact size and a weighted risk formula. Deterministic, with no model involved.
- AI involvement: None.
- Evidence of usefulness: A feature feedback survey with 20 practitioners, then two focus group sessions with 7 attendees in total, a tool demo, a post-demo survey and group discussion. The approach averaged 3.66 out of 5 for enhancing code review, the risk score averaged 3.2 out of 5 for accuracy, and 71% agreed on the chosen metrics. Analysis took 7.4 to 22.43 seconds on three open-source projects.
- Relevance to rudie: It offers a deterministic way to prioritize and explain a change beyond the diff, and its survey instruments are a model for evaluating rudie.
- Verification: fetched primary source

### A novel refactoring and semantic aware abstract syntax tree differencing tool and a benchmark (2025, paper)

- Source: https://dl.acm.org/doi/full/10.1145/3696002
- What it shows: The paper describes the RefactoringMiner-based AST diff tool, which produces an AST diff for a commit or pull request from refactoring instances and matched program element declarations. It also introduces a benchmark of AST node mappings with 800 bug-fixing commits from Defects4J and 188 refactoring commits.
- Levels of detail: Partial. Refactoring instances and matched declarations link to AST node mappings at commit level. The tool's browser view is a separate user interface.
- How it is computed: RefactoringMiner refactoring detection plus statement mapping and AST diff generation. Deterministic, with no model involved.
- AI involvement: None.
- Evidence of usefulness: On the benchmark the tool had the best result in 7 of 8 diff quality dimensions, with higher precision and recall especially on refactoring commits, and execution time comparable to the faster tools. No user study is reported.
- Relevance to rudie: It is the most recent peer-reviewed accuracy evidence for refactoring-aware structural diff, which is a deterministic base layer for summaries.
- Verification: search result only

### ChangePrism (2025, both)

- Source: https://www.computer.org/csdl/proceedings-article/vissoft/2025/951700a069/2aqNImtIDhm, https://ieeexplore.ieee.org/document/11175667
- What it shows: ChangePrism extracts code changes and related information from git history and visualizes them in two parts. A general view shows an overview of different types of code changes across commits, and a detailed view shows the exact source changes for each commit.
- Levels of detail: Yes. A reader starts at the general view across commits and moves to the detailed view for a commit.
- How it is computed: Git history extraction and classification of change types. The classification mechanism is not confirmed from the accessible material.
- AI involvement: None described.
- Evidence of usefulness: None found. It is a VISSOFT 2025 tool paper with a video demonstration.
- Relevance to rudie: It is the clearest 2025 paper that matches rudie's overview-then-detail goal for commits.
- Verification: search result only

### Rasoi (2026, paper)

- Source: https://arxiv.org/abs/2611.16293, https://arxiv.org/html/2611.16293v1
- What it shows: Rasoi is a design probe that maps how a codebase architecture changes after each coding-agent edit. C4-style snapshots record people or external systems, containers, components, directed data or request-flow edges, stable identifiers and layout coordinates. Between versions Rasoi shows a visual diff of which architectural elements and relationships were added, modified or removed, and it lets the developer drill down across C4 abstraction levels in a React Flow viewer.
- Levels of detail: Yes. C4 abstraction levels run from system context down to code-level detail, and each level has version-to-version visual diffs with drill-down.
- How it is computed: Given two snapshots, the diff and rendering are deterministic. The snapshots themselves are not computed by a parser: the coding agent generates diagram.json from the codebase using supplied agent rules and a prompt, and a validator checks it. The viewer also has optional assistant features.
- AI involvement: Required for the snapshots. The coding agent decides the elements, relationships and layout. Optional assistant features exist in the viewer.
- Evidence of usefulness: A one-week longitudinal probe deployment with 12 developers on their own codebases, with daily reflections, post-study interviews, a survey and collected artifacts. Eleven of 12 rated 5 to 7 for better understanding of how codebase parts connect and how a change fits the larger system. Participants reported seeing whether changes stayed in scope, spotting unexpected side effects and regressions, and understanding relations to the whole system. This is qualitative and not a controlled comparison.
- Relevance to rudie: It is the closest 2026 paper to rudie's goal, with multi-level structural visual diffs for agent edits. Its model-written snapshots are the opposite of rudie's reproducibility aim unless snapshots are stored and versioned.
- Verification: fetched primary source

### A systematic literature review on software visualization tools for program comprehension (2026, paper)

- Source: https://link.springer.com/chapter/10.1007/978-3-032-15538-2_41, https://www.springerprofessional.de/en/a-systematic-literature-review-on-software-visualization-tools-f/52033432
- What it shows: A systematic review of recent software visualization tools for program comprehension. It reports that graphs and diagrams, metaphors, and statistics are the prevalent modes, that tools focus on code metrics, dependencies and code changes, and that validation with diverse external participants is needed.
- Levels of detail: Not applicable. It is a review.
- How it is computed: Systematic literature review method.
- AI involvement: None. The review discusses integration of AI as a future direction.
- Evidence of usefulness: Systematic literature review. The number of included studies is not confirmed in the accessible material.
- Relevance to rudie: It is 2026 evidence that code changes, metrics and dependencies are the three topics tools cluster around, and that user-centered validation is still a gap.
- Verification: search result only

### Semantic dependency visualization on code review: a comparative analysis, InView (2026, both)

- Source: https://cbsoft.sbc.org.br/2026/data/papers/sbes/Semantic%20Dependency%20Visualization%20on%20Code%20Review%20A%20Comparative%20Analysis.pdf
- What it shows: InView extends the GitHub pull request interface with semantic dependencies between changes. It applies static analysis and presents results through three features: Threeway Diff, a Dependency Log, and an interactive Dependency Graph integrated with the code diff.
- Levels of detail: Yes. The diff stays central, a log lists detected dependencies, and an interactive graph gives an overview of how changes depend on each other, with links back to the diff.
- How it is computed: Multiple static analysis techniques detect semantic code dependencies, with a browser extension, a database server and an API. Deterministic, with no model involved.
- AI involvement: None.
- Evidence of usefulness: A within-subject controlled experiment with 12 developers from 8 teams across 7 companies, who each reviewed pull requests with InView and with GitHub, plus semi-structured interviews. Dependency detection was higher with InView: on PR2 100% (6 of 6) against 66.6% (4 of 6), and on PR1 an ordinal mean of 0.67 against 0.50. Review time was longer with InView: PR2 10.4 against 5.6 minutes (significant, p = 0.04) and PR1 19.3 against 15.2 minutes (not significant). Developers perceived InView as more effective for understanding changes.
- Relevance to rudie: It is the strongest recent controlled evidence for a change-review visualization, and it makes the accuracy and time trade-off explicit.
- Verification: fetched primary source

## Gaps

- No item studies how a reader understands the work of an agent across a multi-step session. The items look at commits, pull requests, methods, or repository versions as the unit.
- No item compares an overview-plus-detail change interface against a flat diff in a controlled task experiment on AI-generated changes. Rasoi is a qualitative probe, not a comparison.
- No paper reports a reproducible rendering or provenance pipeline for visual change artifacts. Rasoi saves snapshots, but a model writes them.
- Non-code changes such as configuration, notebooks and documentation are not covered by the papers in this file.
- Evidence on the best encoding for churn, age and hotspots is thin. The 1992 line-age view and the 2013 churn heatmaps were not tested in controlled experiments, and the EvoStreets experiment found no 2.5D or VR advantage.
- Some study details and review counts could not be confirmed because publisher pages blocked direct fetch. These are marked search result only in each item.

## Sources

Access date is 2026-12-18 for every URL. "Fetched" means the page or PDF was opened directly in this session. "Search result only" means the URL appeared in search results and the page did not open.

- https://www.cs.kent.edu/~jmaletic/cs63903/papers/Eick92.pdf: fetched, PDF downloaded and text extracted. Seesoft.
- https://www.computer.org/csdl/journal/ts/1992/11/e0957/13rRUx0geBq: search result only. Seesoft publication record.
- https://dl.acm.org/doi/10.1145/1985793.1985868: search result only. CodeCity ICSE 2011 abstract and participant counts.
- https://www.inf.usi.ch/lanza/PUBS/M/Wett2010a.pdf: fetched, PDF downloaded. CodeCity controlled experiment results.
- https://sciencedirect.com/science/article/pii/S0950584913001298: search result only. Software evolution visualization mapping study.
- https://www.cse.chalmers.se/~feldt/publications/feldt_staron_2013_heatmaps_for_supporting_sw_decisions.pdf: fetched, PDF downloaded. Churn and test heatmaps.
- https://dl.acm.org/doi/10.1109/SEAA.2013.61: search result only. Heatmap paper publication record.
- http://ieeexplore.ieee.org/document/6810769: search result only. TeamWATCH paper.
- https://see.uni-bremen.de/wp-content/uploads/2021/03/Comparing-the-EvoStreets-Visualization-Technique.pdf: fetched, PDF downloaded. EvoStreets experiment.
- https://store.computer.org/csdl/proceedings-article/icpc/2019/151900a231/1dlxFBW9YiY: search result only. EvoStreets publication record.
- https://arxiv.org/abs/2003.00643: fetched. Modern software visualization SLR.
- https://link.springer.com/article/10.1007/s12650-020-00647-w: search result only. Published version of the SLR.
- https://onlinelibrary.wiley.com/doi/10.1049/iet-sen.2020.0010: search result only. Multi-view code-smell evolution and pilot study.
- https://www.cs.ubc.ca/~rtholmes/papers/icse_2021_grund.pdf: fetched, PDF downloaded. CodeShovel survey and field study.
- https://arxiv.org/abs/2108.11202: fetched. RefactorInsight abstract and evaluation.
- https://www.computer.org/csdl/proceedings-article/vissoft/2021/314400a115/1yrHqD2F0cw: search result only. ChangeViz abstract and evaluation counts.
- https://par.nsf.gov/servlets/purl/10393905: fetched, PDF downloaded. Provenance architecture evolution review.
- https://www.sciencedirect.com/science/article/pii/S0164121222001820: search result only, direct fetch was blocked by login redirect. ReviewVis abstract and study counts.
- https://www.inf.usi.ch/phd/armenc/publications/Armenti2024a.pdf: fetched, PDF downloaded. Commit animations.
- https://www.computer.org/csdl/proceedings-article/icsme/2024/956800a660/22NQEnmRqQE: search result only. Commit animations publication record.
- https://ieeexplore.ieee.org/document/10794801: search result only. Software city code review paper.
- https://www.computer.org/csdl/proceedings-article/vissoft/2024/284800a144/22MbVq2GcTK: search result only. Software city code review publication record.
- https://link.springer.com/article/10.1007/s10664-024-10600-2: search result only. CHID abstract.
- https://link.springer.com/content/pdf/10.1007/s10664-024-10600-2.pdf: fetched, PDF downloaded. CHID study details.
- https://dl.acm.org/doi/full/10.1145/3696002: search result only. RefactoringMiner AST diff paper and benchmark.
- https://www.computer.org/csdl/proceedings-article/vissoft/2025/951700a069/2aqNImtIDhm: search result only. ChangePrism abstract.
- https://ieeexplore.ieee.org/document/11175667: search result only. ChangePrism publication record.
- https://arxiv.org/abs/2611.16293: fetched. Rasoi abstract and study summary.
- https://arxiv.org/html/2611.16293v1: fetched. Rasoi implementation, study procedure and findings.
- https://link.springer.com/chapter/10.1007/978-3-032-15538-2_41: search result only, direct fetch was blocked by an identity redirect. Program comprehension SLR.
- https://www.springerprofessional.de/en/a-systematic-literature-review-on-software-visualization-tools-f/52033432: fetched. Summary of the same SLR.
- https://cbsoft.sbc.org.br/2026/data/papers/sbes/Semantic%20Dependency%20Visualization%20on%20Code%20Review%20A%20Comparative%20Analysis.pdf: fetched, PDF downloaded. InView paper and study results.

Seen in search results, not used as items:

- https://ieeexplore.ieee.org/document/4339230: Change Distilling, TSE 2007. Change extraction, not visualization.
- https://www.labri.fr/perso/falleri/img/slides/ase14.pdf: GumTree ASE 2014 slides.
- https://capuana.ifi.uzh.ch/publications/PDFs/22544_Improving_CodeDiffVis_for_Code_Review_Visualizations.pdf: bachelor thesis extending ReviewVis.
- https://ieeexplore.ieee.org/document/9054802: EvoStreets observation study, SANER 2020.
- https://www.computer.org/csdl/proceedings-article/scam/2019/493700a163/1fJRO27m4Tu: movement patterns in 3D software visualization.
- https://dl.acm.org/doi/10.1145/3696630.3728583: CRV, visualising developer interactions in code reviews, FSE Companion 2025.
- https://arxiv.org/abs/2412.16061: registered report on 3D repository metrics in software engineering education.
- https://tip.ppj.unp.ac.id/index.php/tip/article/view/1091: SLR on visual-contextual feedback in programming education, 2026.
- https://pypi.org/project/changemap: a 2026 tool, out of paper scope.
- https://github.com/asafkorem/aigh: a 2026 tool, out of paper scope.

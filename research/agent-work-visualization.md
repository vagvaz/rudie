# Visualizing what an AI agent did during a run

This file covers tools and papers about showing what an AI agent did during a run. It covers trajectory and trace viewers for coding agents and benchmarks, LLM observability platforms, session timelines and end-of-session summaries in coding agents, agent-written pull request descriptions, and research from 2023 to 2026 on trajectory analysis, debugging and failure localization. Each item notes the input data, the view, navigation between overview and detail, what is computed deterministically, what a model decides, and whether the trace format is open. Every item was checked on 2026-12-18 against a paper, official documentation, or the source repository.

## Summary

- The repeated design is an overview that can be opened into one step: message rectangles and forks (AGDebugger), two-column conversations plus a commit history (AgentStepper), agent curves and a hierarchical timeline (AgentLens), a span tree (Langfuse, Phoenix, LangSmith), or sample list plus a transcript tab (Inspect). Only AgentStepper links each tool call to the resulting repository change.
- The strongest evidence for a multi-level view comes from small lab studies of debugging or analysis: AgentStepper with 12 participants raised bug identification in the agent program from 17% to 60%, AGDebugger with 14 participants rated its overview visualization 4.1 out of 5, and AgentLens with 14 participants reported a SUS score of 67.5 and 33% to 50% less time on two tasks. None of these measured an end-of-run understanding task on a coding agent.
- When a view compresses text, a model usually writes the compression. AgentStepper asks an LLM to condense each event into one sentence. AgentLens uses an LLM for behavior descriptions and an embedding model for segmentation. Devin Session Insights, Jules final summaries, Copilot PR summaries, and Claude Code titles and compaction are model output.
- The deterministic layer is structure and navigation: message and span trees, step order, timestamps, token and cost counters, commit-per-tool-change, fork columns, and static bundling of a log viewer. No fetched source documents byte-identical rendering.
- Observability platforms have the richest drill-down but stop at spans. Langfuse, LangSmith and Phoenix show model calls, tool calls, tokens and cost. They do not treat a file edit as a change object with before and after content.
- Finding the decisive step from a trace is hard for models. The best long-context model scored 11% on TRAIL, the best failure-attribution method found the failure step 14.2% of the time in Who&When, and AgentDebugX reports 28.8% exact agent-and-step accuracy. A reader-facing view should not depend on a model to pick the key step.
- Agent-written PR descriptions can be wrong in ways that cost review time. Across 23,247 agentic PRs, 1.7% had high message-code inconsistency; those PRs had a 28.3% acceptance rate versus 80.0% and took 55.8 versus 16.0 hours to merge. An earlier study of 18,256 PRs with Copilot-written sections found shorter review time and higher merge likelihood, while developers often added manual text.
- Open formats are partial. OTLP with OpenInference or OpenTelemetry GenAI covers spans, and Langfuse, LangSmith and Phoenix accept OpenTelemetry. Inspect has its own eval log format. Claude Code states that its JSONL transcript format is internal and changes between versions. Copilot, Codex, Devin, Jules and OpenHands exported trajectories do not publish a stable open schema in the fetched material.

## Comparison table

| Name | Year | Input data | More than one level of detail | Computed deterministically | AI involved |
| --- | --- | --- | --- | --- | --- |
| AgentLens | 2024 | Raw LLMAS execution event logs | Yes, curves to time point to task to operation | Structure and views yes; summaries and embeddings no | Required for behavior summaries |
| AgentStepper | 2026 | Instrumented agent events and intermediate repo changes | Yes, event summary to message to commit diff | Navigation and commit history yes; event summaries no | Required for summaries |
| AGDebugger | 2025 | AutoGen agent messages, edits and resets | Yes, overview columns to one message | Yes | None in overview; agents use LLMs |
| AgentDiagnose | 2025 | Agent trajectories, web domain supported | Yes, semantic plots to one trajectory | Plots and metrics mostly rule based | LLM evaluation module |
| Watson | 2024 | Agent prompts and outputs | Single level, inferred reasoning trace | Prompt attribution, details not confirmed | Analysis of LLM agent runs |
| TRAIL | 2025 | 148 annotated agent traces | No viewer described | Expert annotation | Evaluates LLMs as trace debuggers |
| MAST | 2025 | 1,600+ multi-agent traces | No viewer described | Human taxonomy; LLM judge for scale | LLM judge for annotation |
| Who&When | 2025 | Failure logs from 127 multi-agent systems | No viewer described | Annotated agent and step labels | Evaluates LLM attribution methods |
| AgentRx | 2026 | 170 failed trajectories, 11 task settings | Yes, step validation log to final localization | Constraint checks yes | LLM judge selects critical step |
| AgentDebugX | 2026 | Failed agent trajectories | Yes, web console and diagnosis loop | Rerun and tooling yes | DeepDebug model diagnosis |
| AgentOps taxonomy | 2024 | Survey of AgentOps tools | No, taxonomy only | Mapping study | None |
| LLM Agent Trajectory Analysis survey | 2026 | 55 papers, 2025 to April 2026 | No, survey | Not applicable | Not applicable |
| Generative AI for PR Descriptions | 2024 | 18,256 PRs with AI-written sections | No, empirical study | Statistical analysis | Copilot text generation studied |
| How AI Coding Agents Communicate | 2026 | Agent PRs from five agents in AIDev | No, empirical study | Statistical analysis | Agent-written descriptions studied |
| Message-Code Inconsistency in Agent PRs | 2026 | 23,247 agentic PRs, 974 annotated | No, empirical study | Annotation and statistics | Agent descriptions studied |
| LangSmith | 2026 docs | Traces, threads, runs, trajectories | Yes, Trajectory, Turns and Details views | Display and heuristics yes; data from SDK | Optional evaluation features |
| Langfuse | 2026 docs | Traces, observations, sessions | Yes, nested observation view to one observation | Aggregation yes; data from SDK | Optional LLM-as-a-judge evaluation |
| Arize Phoenix | 2026 docs | OTLP traces with OpenInference | Yes, trace table to span tree to span | Aggregation yes; data from SDK | Optional PXI agent and evaluators |
| Inspect AI | 2024 | Eval logs from tasks and agents | Yes, samples table to messages, scoring, metadata | Yes | Optional model-graded scorers |
| OpenHands Trajectory Visualizer | 2025 | Exported OpenHands trajectory JSON | Partial, timeline list to step detail | Yes | None |
| Claude Code sessions | 2026 docs | JSONL session transcripts | Partial, session list to transcript to message | Storage and export yes | Titles and compaction summaries |
| Devin Session Insights | 2026 docs | Completed Devin session trace | Yes, metrics and issues to timeline and tabs | Metrics and grouping partly rule based | AI-generated analysis required |
| Google Jules | 2026 docs | Task run in a VM | Yes, activity feed to file diff | Activity and diff views yes | Explanations and final summary |
| GitHub Copilot sessions | 2026 docs | Cloud and local agent sessions | Yes, sessions list to log and overview | Log display yes; sync and query use models | Session summaries and PR summary |
| OpenAI Codex Cloud | 2026 docs | Cloud task workspace | Yes, task summary and diff to files | Diff view yes | Codex task and summary |

## Items

### AgentLens (2024, both)

- Source: https://arxiv.org/abs/2402.08995, https://arxiv.org/html/2402.08995v1
- What it shows: The input is raw execution event logs from an LLM-based multi-agent autonomous system (LLMAS), with agent, location, task, operations, memory writes, conversations and LLM invocations. The interface has an Outline View with one colored curve per agent over time, interactive interactions and topic search; an Agent View that reveals a time point, its tasks, its operations and the LLM invocation context; and a Monitor View that redraws the system around the current focus. Trace format: the paper defines a four-layer behavior structure built from logs; no open schema and no public repository were confirmed.
- Levels of detail: Yes. The Outline View summarizes each agent timeline into N segments (N=10 in the experiments), supports zooming that re-segments the visible range, and clicking a time point opens the Agent View where details are revealed step by step. A cause trace links events through explicit and implicit relations.
- How it is computed: Hybrid. An external LLM writes a concise behavior description with text and emoji. A text embedding model (1536 dimensions in the paper) embeds descriptions. Change point detection segments the timeline, cosine similarity above a threshold proposes implicit causes, and PCA supports the line encoding. The views are deterministic given those outputs.
- AI involvement: Required for behavior descriptions and embeddings; the LLM decides how a span of events is named and grouped.
- Evidence of usefulness: User study with 14 participants, compared against a baseline that replays existing visualizations. SUS score 67.5. Time on single-agent tasks fell by 33% (T1) and 50% (T2) without lower accuracy. All participants agreed the event summaries were informative. The systems studied are multi-agent simulations, not coding agents.
- Relevance to rudie: It is the clearest published design for hierarchical temporal summarization with zoom-dependent re-segmentation, and it shows the cost: a model names the segments.
- Verification: fetched primary source

### AgentStepper (2026, both)

- Source: https://arxiv.org/abs/2602.06593, https://arxiv.org/html/2602.06593v1
- What it shows: The input is a stream of events captured through an API inserted into a software development agent: before and after each LLM query and tool invocation, plus repository modifications. The web UI shows a run list, a two-column conversation view that separates the agent-LLM conversation from the agent-tool conversation, a message inspector with metadata, full JSON content and a comparison of two messages, and a side panel that presents every repository modification as a commit with a commit message and diff. Breakpoints, stepping and editing of prompts, responses, tool calls and outputs are supported in live mode. Trace format: an AgentStepper API and backend; the paper states that code and data are publicly available, but the repository URL and license were not confirmed.
- Levels of detail: Yes. Chat bubbles show a one-sentence summary of each event. Opening a message shows full content and diffs between messages. Each modification links to a commit in the side panel, which opens the exact code diff. The commit history is independent of the repository's own version control and advances after each tool invocation.
- How it is computed: LLM summarization prompts produce one sentence per event, using four prompts for the four message types and giving the model the preceding event so it highlights what changed. The commit history and diff viewer are deterministic git operations. Navigation, breakpoints and comparison are deterministic.
- AI involvement: Required for the one-sentence event summaries; the summarizer decides what detail to keep. The debugger mechanics do not use a model.
- Evidence of usefulness: User study with 12 participants. Bug identification in the agent program succeeded for 17% of the control group and 60% of the AgentStepper group. Mean trajectory comprehension was 64% versus 67%, so interpretation gains were small. Frustration fell from 5.4 to 2.4 out of 7. Integration into ExecutionAgent, SWE-agent and RepairAgent took 5 to 7 API calls and 39 to 42 edited lines.
- Relevance to rudie: The closest existing design to rudie's goal. It puts intermediate code changes, event summaries and full messages in one interface with an explicit overview-to-detail path. Its summaries are model output and must be recorded as such.
- Verification: fetched primary source

### AGDebugger (2025, both)

- Source: https://arxiv.org/abs/2503.02068, https://arxiv.org/html/2503.02068v1, https://github.com/microsoft/agdebugger, https://api.github.com/repos/microsoft/agdebugger
- What it shows: The input is a multi-agent conversation from AutoGen: sender, recipient, content, metadata, tool use and state changes. The UI has a message composer and queue, a message history with reset-to-checkpoint and edit controls, and a conversation overview. In the overview each message is a rectangle, a conversation is one vertical column ordered top to bottom, a reset forks the conversation into a new column, and color can encode message type, sender or recipient. Hover shows metadata and clicking scrolls the history to that message. Trace format: AutoGen message objects and checkpoints; no open trace schema. The code is MIT licensed on GitHub and had 78 stars on 2026-12-18.
- Levels of detail: Yes. The fork-and-column overview gives a map of attempts and edits; a click opens the full message in the history panel. A passing or failing mark can be attached to a session.
- How it is computed: Deterministic layout from the message log and reset history. Rectangle positions are rule based. No model is used in the overview.
- AI involvement: None in the visualization or checkpointing. The agent team under test uses LLMs.
- Evidence of usefulness: Formative interviews with 5 agent developers. Two-part user study with 14 participants (6 in error identification, 8 in steering). In part 1, five of six preferred AGDebugger to a log-only baseline, while the quality of error descriptions was equal. In part 2, the overview visualization was rated 4.1 out of 5 and message reset and edit 4.9 out of 5. Only 2 of 8 participants reached the exact correct answer while steering. Participants spent about 10 of 15 minutes reading messages before editing.
- Relevance to rudie: The fork-column overview is a cheap deterministic way to show alternative attempts, resets and subagents. The study also warns that an overview does not by itself remove the cost of reading long conversations.
- Verification: fetched primary source

### AgentDiagnose (2025, both)

- Source: https://aclanthology.org/2025.emnlp-demos.15/, https://api.github.com/repos/oootttyyy/AgentDiagnose
- What it shows: The input is an agent trajectory with observations, reasoning and tool actions. The toolkit has an evaluation module that scores five competencies (backtracking and exploration, task decomposition, observation reading, self-verification, objective quality) and a visualization module with t-SNE action embeddings, interactive word clouds and state-transition timeline plots. Selecting a region in the embedding plot filters the trajectories shown in a trajectory tab. The present release fully supports the web domain. Trace format: a modular reader for agent trajectories; the exact input schema was not confirmed. GitHub API reports 10 stars and no detected license.
- Levels of detail: Yes at the analysis level. Semantic plots and word clouds give a corpus overview; selecting an area narrows to individual trajectories, then to their navigation paths.
- How it is computed: The evaluation module is described as lightweight and LLM-powered, with designed criteria and pattern checks. The visualization module uses embeddings, word frequency and transition plots; the rendering is deterministic given the scores and embeddings.
- AI involvement: The evaluation scores depend on an LLM. Whether the action embeddings use a model is not confirmed from the abstract.
- Evidence of usefulness: On 30 manually annotated trajectories, automatic metrics had a mean Pearson correlation of 0.57 with human judgments, rising to 0.78 for task decomposition. Filtering the 46,000-example NNetNav-Live dataset to the top 6,000 trajectories and fine-tuning Llama-3.1-8B improved WebArena success by 0.98 with 13% of the data.
- Relevance to rudie: It shows a corpus-level overview across many runs, which rudie may need for comparing agent runs, and it separates a scoring model from the plots.
- Verification: fetched primary source

### Watson (2024, both)

- Source: https://arxiv.org/abs/2411.03455
- What it shows: The input is the prompts and outputs of a fast-thinking LLM agent. Watson retroactively infers a reasoning trace for each decision using prompt attribution. The output is a text reasoning trace used by a human or an automated pipeline to debug failures. Trace format: a framework output, not an open schema. No graphical interface was confirmed.
- Levels of detail: Single level. The reasoning trace is attached to a decision or failure; no overview view is described.
- How it is computed: Prompt attribution over the agent's prompts and outputs. The exact attribution technique and whether it calls an LLM were not confirmed from the abstract.
- AI involvement: The observed agent is LLM-based. Watson analyzes the model's reasoning; model dependence of the attribution step is not confirmed.
- Evidence of usefulness: Evaluated in manual debugging and automated correction on MMLU and with AutoCodeRover and OpenHands on SWE-bench-lite. The abstract reports actionable insights and targeted interventions; no user study size was confirmed.
- Relevance to rudie: It addresses the "why" behind a step, which a trace alone lacks. The inferred reasoning is not reproducible from the trace without the same model and prompt attribution, so it fits as an optional layer.
- Verification: fetched primary source

### TRAIL (2025, paper)

- Source: https://arxiv.org/abs/2505.08638
- What it shows: The input is agentic workflow traces from single-agent and multi-agent systems in software engineering and open-world information retrieval. TRAIL contributes a formal taxonomy of error types and 148 large human-annotated traces. Trace format: a dataset of traces built on existing agentic benchmarks; no unified open schema is claimed.
- Levels of detail: No viewer is described in the fetched material. It is a benchmark of traces with error labels for evaluating trace-debugging models.
- How it is computed: Expert human annotation using the taxonomy. The dataset is a ground truth for evaluating model analysis.
- AI involvement: The task is to evaluate long-context LLMs as trace debuggers. The best model reported, Gemini-2.5-pro, scored 11%.
- Evidence of usefulness: 148 human-annotated traces; public dataset and code. The 11% best score shows that current models poorly localize and reason about agent errors.
- Relevance to rudie: The error taxonomy is a candidate label set for computed trace annotations, and the 11% result argues against a model-written explanation of what went wrong.
- Verification: fetched primary source

### MAST (Why Do Multi-Agent LLM Systems Fail?) (2025, paper)

- Source: https://arxiv.org/abs/2503.13657
- What it shows: The input is execution traces from multi-agent LLM systems. MAST-Data holds 1,600+ annotated traces from 7 popular frameworks. The Multi-Agent System Failure Taxonomy defines 14 failure modes in 3 categories: system design issues, inter-agent misalignment, and task verification. Trace format: an annotated trace dataset; taxonomy released publicly; schema not confirmed.
- Levels of detail: No viewer is described in the fetched material. It provides a taxonomy and annotated dataset for classification.
- How it is computed: The taxonomy was built by close analysis of 150 traces with expert human annotators, with inter-annotator agreement kappa 0.88. An LLM-as-a-Judge pipeline scales annotation and was checked against human annotations.
- AI involvement: A model annotates failures at scale. The labels come from a human-derived taxonomy, so the label space is fixed while the assignment is model output.
- Evidence of usefulness: 1,600+ traces, 7 frameworks, kappa 0.88 for the human taxonomy, and analysis across GPT-4, Claude 3, Qwen2.5 and CodeLlama on coding, math and general agent tasks.
- Relevance to rudie: A fixed failure taxonomy is a reusable deterministic vocabulary for tags or filters. Model assignment of labels should be stored with provenance.
- Verification: fetched primary source

### Who&When (2025, paper)

- Source: https://arxiv.org/abs/2505.00212
- What it shows: The input is failure logs from LLM multi-agent systems. The Who&When dataset contains failure logs from 127 systems with annotations that name the responsible agent and the decisive error step. It defines and evaluates three automated failure-attribution methods. Trace format: failure logs with annotations; code and dataset released; schema not confirmed.
- Levels of detail: No viewer is described in the fetched material. Outputs are an agent label and a step index.
- How it is computed: Automated attribution methods whose details are not confirmed from the abstract. The best method reaches 53.5% accuracy for the responsible agent and 14.2% for the failure step; some methods do worse than random.
- AI involvement: Evaluated methods use LLMs, including o1 and DeepSeek R1, which did not reach practical usability for step attribution.
- Evidence of usefulness: 127 systems; best agent accuracy 53.5%, best step accuracy 14.2%. The gap measures how hard step-level attribution is.
- Relevance to rudie: It quantifies why a model should not be trusted to highlight "the step where it went wrong" without linking evidence a reader can check.
- Verification: fetched primary source

### AgentRx (2026, paper)

- Source: https://arxiv.org/abs/2602.02475
- What it shows: The input is a failed agent execution trajectory. The paper releases a benchmark of 170 trajectories across 11 task settings, each annotated with a critical failure step and a category from a grounded-theory taxonomy. AgentRx synthesizes constraints, evaluates them step by step, and produces an auditable validation log of constraint violations with associated evidence. An LLM judge uses that log to choose the critical step and category. Trace format: benchmark trajectories plus a validation log; schema not confirmed.
- Levels of detail: Yes at the diagnostic level. A per-step validation log with violations and evidence is the detail; the final critical step and category are the summary.
- How it is computed: Constraint synthesis and stepwise checks are explicit and inspectable; the LLM judge performs the final localization.
- AI involvement: Required for constructing constraints or judging, or both; model decides the final critical step and category from the evidence log.
- Evidence of usefulness: 170 trajectories, 11 task settings. The abstract reports a 75% average improvement in step localization over prior work and adds failure category attribution. Accepted to EMNLP Findings 2026.
- Relevance to rudie: The auditable evidence log is the right pattern: model output is backed by per-step observations. Rudie can keep the log and treat the localization as a labeled suggestion.
- Verification: fetched primary source

### AgentDebugX (2026, both)

- Source: https://arxiv.org/abs/2607.18754
- What it shows: The input is a failed agent execution trajectory. AgentDebugX organizes debugging as Detect, Attribute, Recover and Rerun. DeepDebug performs multi-turn root-cause diagnosis through global trajectory understanding, structure-guided investigation and cross-examination. The toolkit provides a Python library, CLI, web console and installable agentic skill, plus an opt-in Error Hub for sharing scrubbed failure-diagnosis-repair bundles. Trace format: toolkit input and error bundles; schema and license not confirmed.
- Levels of detail: Yes. The web console exposes the trajectory and the diagnosis loop; the summary is a diagnosed cause with a repair that can be rerun.
- How it is computed: Model-driven diagnosis and repair; reruns execute the repaired configuration. The deterministic part is the recording and rerun harness.
- AI involvement: Required. DeepDebug and the repair loop use models.
- Evidence of usefulness: On Who&When, DeepDebug reached 28.8% exact agent-and-step accuracy on qwen3.5-9b versus 21.7% for the strongest single-pass baseline. On GAIA it repaired 13 of 73 failed tasks in a single rerun versus 4 to 6 for three self-correction baselines, raising accuracy from 55.8% to 63.6%.
- Relevance to rudie: It shows the current ceiling for model-driven diagnosis and the value of closing the loop with a rerun. Both depend on a model and are not reproducible as a fixed artifact.
- Verification: fetched primary source

### AgentOps taxonomy (2024, paper)

- Source: https://arxiv.org/abs/2411.05285
- What it shows: The input is prior AgentOps tools and agent lifecycle artifacts. The paper presents a taxonomy of the artifacts and associated data that should be traced across the agent lifecycle to achieve observability for monitoring, logging and analytics. It is a 12-page paper with 3 figures. Trace format: the paper is about choosing what to record, not a schema.
- Levels of detail: No visual interface. It is a reference template of artifacts and data.
- How it is computed: A systematic mapping study of existing AgentOps tools. No model.
- AI involvement: None in the taxonomy.
- Evidence of usefulness: A peer preprint describing a taxonomy derived from a mapping study; no user study or adoption measure was found.
- Relevance to rudie: A checklist of what an agent trace should retain so later views can be computed without rerunning the agent.
- Verification: fetched primary source

### A Survey for LLM Agent Trajectory Analysis (2026, paper)

- Source: https://arxiv.org/abs/2612.05702
- What it shows: This survey reviews 55 papers published between early 2025 and April 2026 across software engineering, AI and HCI. It organizes the field around failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. Trace format: not applicable.
- Levels of detail: No visual interface. It maps methods, tools and benchmarks.
- How it is computed: Literature review and synthesis. No model computation.
- AI involvement: Not applicable to the artifact.
- Evidence of usefulness: Accepted by IEEE Transactions on Software Engineering 2026 (vol. 52, no. 11, pp. 3406-3426). It reports that step-level attribution accuracy remains limited and benchmarks lack diversity.
- Relevance to rudie: A current map of the field and of tool categories, useful for finding items beyond this file and for confirming that step attribution is unsolved.
- Verification: fetched primary source

### Generative AI for Pull Request Descriptions (2024, paper)

- Source: https://arxiv.org/abs/2402.08967
- What it shows: The input is GitHub pull requests whose description sections were generated by GitHub Copilot for Pull Requests, which can generate a change summary and a walkthrough with links to code. The study examines 18,256 such PRs with a mixed-methods design. Trace format: not applicable; the observed artifact is the PR description.
- Levels of detail: Not a visual interface. It studies generated summaries and developer edits to them.
- How it is computed: Empirical and qualitative analysis of PR metadata and developer responses. The summaries themselves are model output.
- AI involvement: The artifact is LLM-generated PR text; the study measures adoption, review time, merge outcomes and manual edits.
- Evidence of usefulness: 18,256 PRs. The study reports an adoption uptick, shorter review time, higher likelihood of merge, and that developers often add manual input to automated descriptions.
- Relevance to rudie: Evidence that a model-written change summary can save review effort, plus the observed human habit of adding context that the summary missed.
- Verification: fetched primary source

### How AI Coding Agents Communicate: Pull Request Descriptions and Reviewer Responses (2026, paper)

- Source: https://arxiv.org/abs/2602.17084
- What it shows: The input is pull requests created by five AI coding agents in the AIDev dataset. It analyzes description length and structural features and reviewer response: review activity, response time, sentiment and merge outcomes. Trace format: not applicable.
- Levels of detail: Not a visual interface. It compares description characteristics across agents and relates them to review interaction.
- How it is computed: Statistical and content analysis of PR text and reviewer activity. Descriptions are model output.
- AI involvement: The PR descriptions come from coding agents; the study measures how reviewers respond.
- Evidence of usefulness: Five agents studied; sample size and effect sizes were not confirmed from the abstract. It reports distinct PR description styles associated with differences in reviewer engagement, response time and merge outcomes.
- Relevance to rudie: The agent's presentation of its own work shapes review. A summary view could expose the features that reviewers look for, such as changed files and test evidence.
- Verification: fetched primary source

### Analyzing Message-Code Inconsistency in AI Coding Agent-Authored Pull Requests (2026, paper)

- Source: https://arxiv.org/abs/2601.04886
- What it shows: The input is 23,247 agentic PRs across five agents, with 974 manually annotated PRs, to measure PR message-code inconsistency (PR-MCI). It identifies eight PR-MCI types. Trace format: not applicable.
- Levels of detail: Not a visual interface. It defines an inconsistency measure and labels.
- How it is computed: Manual annotation and statistical tests comparing PR messages with the actual code changes. The PR messages are model output.
- AI involvement: The PR descriptions come from coding agents. The paper calls for verification mechanisms.
- Evidence of usefulness: 406 PRs (1.7%) had high PR-MCI. The most common type, "descriptions claim unimplemented changes", was 45.4% of issues. High-MCI PRs had a 28.3% acceptance rate versus 80.0% and took 55.8 versus 16.0 hours to merge.
- Relevance to rudie: Direct evidence that a model-written summary can describe work it did not do. Any generated caption should be paired with checkable evidence from the diff.
- Verification: fetched primary source

### LangSmith (2026 docs, tool)

- Source: https://docs.langchain.com/langsmith/observability-concepts, https://docs.langchain.com/langsmith/view-traces
- What it shows: The input is runs, traces, threads and trajectories sent by an SDK or OpenTelemetry. A trace is a tree of runs. A thread is a sequence of traces for a session. A trajectory is a flat ordered list of messages. The Trajectory view renders each turn as a block with the model response, tool calls and tool results, plus tokens, cost and model name; thinking blocks are collapsed; subagents open as a nested view; tool calls link to their run in the Details view. The Turns view gives a compact card per turn. The Details view shows inputs, outputs, metadata, timing, errors and child runs. A thread can be downloaded as Markdown. Trace format: runs over OpenTelemetry, delivered through a hosted or self-hosted LangSmith service.
- Levels of detail: Yes. Trajectory or Turns view gives an overview; a click opens the Details view at that run; subagents nest one more level.
- How it is computed: Display and grouping are deterministic; input and output fields on turn cards are chosen by heuristics and can be overridden with a format pane.
- AI involvement: None in the fetched trace views. LLM evaluation is a separate documented feature; model behavior in other features was not confirmed.
- Evidence of usefulness: Official documentation for a widely used platform. No independent user study or adoption count was found.
- Relevance to rudie: The Trajectory, Turns and Details split is a proven interaction pattern for agent sessions. Its unit is runs and messages, not file changes, and the platform is not an open trace schema by itself.
- Verification: fetched primary source

### Langfuse (2026 docs, tool)

- Source: https://langfuse.com/docs/observability/overview, https://langfuse.com/docs/observability/data-model, https://api.github.com/repos/langfuse/langfuse
- What it shows: The input is traces composed of observations: LLM calls, tool calls, retrieval steps and custom logic. Observations can be nested to reflect application structure. A trace groups observations sharing a trace_id; traces can be grouped into sessions. Trace-level attributes include user_id, session_id, tags and metadata. Documentation lists token and cost tracking, scores, custom dashboards and alerts. Trace format: built on OpenTelemetry for ingestion and self-hosting is documented. GitHub API reports 38,798 stars on 2026-12-18 and license "Other", so the exact license split was not confirmed.
- Levels of detail: Yes. A session groups traces; a trace expands into nested observations; an observation holds inputs, outputs, timing and metadata.
- How it is computed: Ingestion, storage and aggregation are deterministic. Display is a tree of observations.
- AI involvement: None in the trace view. LLM-as-a-judge evaluation is a documented optional feature. Whether other features such as Topics use a model was not confirmed.
- Evidence of usefulness: Large open-source adoption (38,798 stars). No user study was found.
- Relevance to rudie: A self-hostable, OpenTelemetry-based store with sessions and cost tracking. It has no code-change object, and it is a platform rather than an archive format.
- Verification: fetched primary source

### Arize Phoenix (2026 docs, tool)

- Source: https://arize.com/docs/phoenix, https://api.github.com/repos/Arize-ai/phoenix
- What it shows: The input is traces sent over OpenTelemetry with OpenInference instrumentors. A trace records one agent run step by step: model calls, retrievals, tool calls and custom code. The UI opens a trace from a traces table into a span tree and then a selected span with messages and errors. Traces can be grouped into sessions, and token cost is summed per trace, session and project. Trace format: OTLP plus OpenInference; the server stores data in SQLite or PostgreSQL. License is Elastic License 2.0 per the docs; GitHub API reports 12,716 stars.
- Levels of detail: Yes. Traces table to span tree to individual span with inputs, outputs, errors, timing and annotations. Sessions give the multi-turn view.
- How it is computed: Span storage, tree display and cost aggregation are deterministic. Evaluators produce annotations and can be code, LLM or human based.
- AI involvement: Optional. An in-app agent called PXI can query traces and datasets; LLM evaluators score spans or sessions. Neither is needed to view traces.
- Evidence of usefulness: 12,716 stars. No user study was found; evaluation claims are from the docs.
- Relevance to rudie: An open-source, OTel-native viewer with cost and session aggregation and a local deployment path. It still lacks file-change semantics.
- Verification: fetched primary source

### Inspect AI (2024, tool)

- Source: https://inspect.aisi.org.uk/, https://inspect.aisi.org.uk/log-viewer.html, https://api.github.com/repos/UKGovernmentBEIS/inspect_ai
- What it shows: The input is evaluation logs from Inspect tasks, datasets, solvers, tools and scorers, including agent evaluations and external agents such as Claude Code, Codex CLI and Gemini CLI. Inspect View lists samples with scores and opens a sample into tabs for messages (including tool calls), scoring (full input, answer, explanation) and metadata, with task info such as dataset, solver, scorer, git revision and token usage. It supports filtering and sorting by score and a live view. `inspect view bundle` produces a static directory with the viewer and logs for a web server or Hugging Face Space. Trace format: Inspect eval logs; details of the on-disk schema were not confirmed. MIT licensed; 3,568 stars on 2026-12-18.
- Levels of detail: Yes. Log history and sample table with scores are the overview; a sample opens into messages, scoring and metadata; filtering by score narrows the list.
- How it is computed: Log parsing, tables, filters and the static bundle are deterministic viewer functions. Static bundles use HTTP range requests to read logs.
- AI involvement: None in the viewer. Scorers can be model-graded, and the abstract of the framework's use includes model graders, which is optional.
- Evidence of usefulness: Official framework from the UK AI Security Institute and Meridian Labs, used for frontier evaluations; 3,568 stars. No user study of the viewer was found.
- Relevance to rudie: The closest open-source pattern for a reproducible, publishable evaluation artifact: logs plus a viewer bundled into static files, with samples to messages drill-down.
- Verification: fetched primary source

### OpenHands Trajectory Visualizer (2025, tool)

- Source: https://github.com/OpenHands/trajectory-visualizer, https://api.github.com/repos/OpenHands/trajectory-visualizer
- What it shows: The input is a trajectory exported from OpenHands as JSON, or a GitHub workflow run. The UI shows a timeline: actions such as commands, edits and searches in blue; observations such as messages and errors in gray or red; each step shows timestamp, title, content and metadata. Trajectories can be uploaded, loaded from a URL or embedded in the URL, and steps can be traversed with arrow keys or clicks. Trace format: OpenHands export JSON converted by the app; license stated in README as MIT, GitHub API reports no detected license. 54 stars; repository created 2025-02-27.
- Levels of detail: Partial. The timeline is a single chronological list with per-step content; there is no aggregate summary or grouping beyond the color coding.
- How it is computed: Deterministic conversion and rendering of the trajectory JSON. No model.
- AI involvement: None in the viewer.
- Evidence of usefulness: 54 stars; README only. No user study was found.
- Relevance to rudie: A small, deterministic step timeline that shows how little is needed to replay a coding agent's actions, and how little it offers at the overview level.
- Verification: fetched primary source

### Claude Code sessions (2026 docs, tool)

- Source: https://code.claude.com/docs/en/sessions.md, https://code.claude.com/docs/en/cli-reference, https://code.claude.com/docs/en/common-workflows
- What it shows: The input is the local session record. Claude Code saves each session as JSONL at `~/.claude/projects/<project>/<session-id>.jsonl`; each line is a JSON object for a message, tool use or result, model request record, or metadata. The docs state that this entry format is internal and changes between versions. `/export` writes a plain-text transcript. Headless runs can return JSON or stream-json with session ID, usage and cost. The session picker lists sessions with name, generated title, summary or first prompt; `claude --from-pr` finds sessions linked to a pull request. Trace format: internal JSONL, explicitly not a stable open schema.
- Levels of detail: Partial. Session picker, then transcript, then message. There is no built-in overview visualization of the work; `/export` is a rendered transcript.
- How it is computed: Transcript storage, resume, branching and export are deterministic. A session title is generated by a background request to a small model. `/compact` replaces history with a model-written summary.
- AI involvement: The agent is an LLM. Generated titles and compaction summaries are model output; the transcript is a record.
- Evidence of usefulness: Official documentation; no user study or adoption count. The docs warn that scripts parsing transcripts directly can break on any release.
- Relevance to rudie: A concrete example of a rich local trace with no stable schema, and of model summaries stored alongside it. Rudie should not parse it as a long-term format; it should adopt an open schema such as ATIF.
- Verification: fetched primary source

### Devin Session Insights (2026 docs, tool)

- Source: https://docs.devin.ai/product-guides/session-insights (redirects to https://docs.devin.ai/llms-full.txt)
- What it shows: The input is a completed Devin session. The Insights modal shows four overview metrics (ACU usage, user messages, session size XS to XL, and task category with languages and tools), then three analysis tabs. Issue Timeline lists detected issues grouped by label and impact and a chronological color-coded timeline (red high-impact issue, yellow medium, gray significant event, green value provided). Actionable Feedback shows a rewritten prompt with change explanations and suggested environment or repo actions. Knowledge Usage lists useful and misleading Knowledge items. Trace format: proprietary Devin session data; no open schema published in the fetched docs.
- Levels of detail: Yes. Four metrics and grouped issues are the overview; the Issue Timeline and its events are the detail; the API describes a session analysis object with AI-generated analysis.
- How it is computed: A lightweight classification (category, languages, tools) is generated automatically at session end. A full analysis is generated for L and XL sessions or on demand and takes about a minute. The analysis and improved prompt are AI-generated. ACU usage and message counts are measured.
- AI involvement: Required for Session Insights. The model decides issue labels, impact, explanations, improved prompt and knowledge usefulness.
- Evidence of usefulness: Official docs; no independent study or adoption number. The docs describe patterns to interpret but give no accuracy measurement.
- Relevance to rudie: The strongest commercial example of an end-of-session summary on a coding agent, and the clearest illustration of the AI dependence rudie wants to avoid. The fixed metric row is a useful deterministic component.
- Verification: fetched primary source

### Google Jules (2026 docs, tool)

- Source: https://jules.google/docs/, https://jules.google/docs/running-tasks/
- What it shows: The input is a task run in a VM with repository access. While working, Jules shows an activity feed as steps complete, inline explanations of changes, a mini diff per file and a full diff editor. At the end it gives a final summary with files changed, total runtime, lines added, changed and removed, and an option to create a branch with a commit message. Trace format: proprietary; no exported trace schema was confirmed in the fetched docs.
- Levels of detail: Yes. Activity feed and per-file mini diffs are the overview; the diff editor and individual change explanations are the detail.
- How it is computed: Activity capture and diff rendering are deterministic. The inline explanations and final summary are written by the agent model. Runtime and line counts are measured.
- AI involvement: Required for explanations and the final summary. The docs do not separate which parts are model text versus computed metrics beyond the listed runtime and line counts.
- Evidence of usefulness: Official docs; no user study or adoption number was found.
- Relevance to rudie: It combines step activity, per-file diffs and a compact measured footer (runtime, line counts). That footer is the kind of deterministic summary rudie can compute without a model.
- Verification: fetched primary source

### GitHub Copilot sessions and PR summaries (2026 docs, tool)

- Source: https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github, https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/manage-and-track-agents, https://docs.github.com/en/copilot/how-tos/copilot-on-github/copilot-for-github-tasks/create-a-pr-summary
- What it shows: The input is an agent session from Copilot in the cloud, Copilot CLI, IDE plugins or the Copilot app. Opening a session shows a session log and overview with progress, token usage and session length. Session logs show internal reasoning and the tools used. Commits from the cloud agent link to the session logs. Sessions can be shared for view-only access, and Copilot can search synced session history through natural language queries. For pull requests, a Copilot action in the description or comment field generates a summary; the docs note that it ignores existing description content. Trace format: proprietary session data, syncs to the GitHub account when enabled; no open schema published.
- Levels of detail: Yes. Sessions list to session log and overview to individual tools and reasoning; a PR summary is a separate one-shot artifact.
- How it is computed: Session recording and display are products of the agent run. The PR summary is model output. Natural-language session search uses a model.
- AI involvement: Required for summaries and session query. The agent's own reasoning is model output, not a computed explanation.
- Evidence of usefulness: Official docs. The empirical PR papers in this file study related Copilot PR text. A user study of the session log view was not found.
- Relevance to rudie: A major coding agent exposes work at two levels, tokens and length plus reasoning and tool events, and ties commits back to session logs. The link from commit to log is a good provenance idea.
- Verification: fetched primary source

### OpenAI Codex Cloud (2026 docs, tool)

- Source: https://learn.chatgpt.com/docs/cloud
- What it shows: The input is a cloud coding task with its own workspace. The task page lets a reader inspect changed files and check results, read the summary and diff, request follow-up changes, and commit or open a pull request. Trace format: proprietary; the fetched page gives no export or schema details.
- Levels of detail: Yes at a coarse level. Task summary and diff are the overview; changed files and the diff content are the detail; follow-up messages are actions, not a documented trace view.
- How it is computed: Diff and file views are rendered from the workspace. The task summary is model output.
- AI involvement: Required. Codex performs the task and writes the summary.
- Evidence of usefulness: Official documentation only; no user study, adoption number or accuracy check was found on the fetched page.
- Relevance to rudie: It shows the default end state of a cloud coding agent: a summary, a diff, and a pull request. It gives no intermediate per-step artifact that rudie could reproduce without the run.
- Verification: fetched primary source

## Gaps

- No coding agent product in this file publishes an open, stable trace schema. Claude Code explicitly calls its JSONL internal and version dependent. Copilot, Codex, Devin, Jules and OpenHands exports are documented only as product features. The open schema work sits in the sibling file on ATIF and telemetry conventions.
- No item combines a deterministic overview of what changed, a step-level trace and a diff in one reproducible artifact. AgentStepper is closest, but its event summaries use an LLM and it needs instrumentation of the agent.
- No controlled study evaluates an end-of-run summary view for coding agents. The user studies found are small lab studies of debuggers and analysis tools (12, 14 and 14 participants) on debugging or exploration tasks, not on a reader understanding a finished run. Commercial session views have no independent evaluation.
- No study was found that evaluates the accuracy of agent-written end-of-session summaries, as distinct from PR descriptions or commit messages. The PR inconsistency study measures a related artifact.
- Deterministic rendering and byte-identical reproducibility are not documented by any tool. No fetched source commits to stable output across renderer versions, and agent runs themselves vary between executions.
- Benchmark trajectory viewers are covered only for Inspect and OpenHands. Other evaluation harnesses and agent frameworks were not surveyed, and the field moves quickly, so 2026 tools may be missing.

## Sources

All URLs were accessed on 2026-12-18.

### Fetched primary sources or documentation

- https://arxiv.org/abs/2505.08638: fetched. TRAIL abstract, 148 traces, 11% best score.
- https://arxiv.org/abs/2503.13657: fetched. MAST abstract, 1,600+ traces, 14 modes, kappa 0.88.
- https://arxiv.org/abs/2411.05285: fetched. AgentOps taxonomy abstract.
- https://arxiv.org/abs/2505.00212: fetched. Who&When abstract, 127 systems, 53.5% and 14.2%.
- https://arxiv.org/abs/2602.06593: fetched. AgentStepper abstract.
- https://arxiv.org/html/2602.06593v1: fetched. AgentStepper UI, summarization, integration and user study details.
- https://aclanthology.org/2025.emnlp-demos.15/: fetched. AgentDiagnose abstract, metrics and correlation.
- https://api.github.com/repos/oootttyyy/AgentDiagnose: fetched. 10 stars, no detected license.
- https://arxiv.org/abs/2612.05702: fetched. Survey abstract, 55 papers, TSE 2026 reference.
- https://arxiv.org/abs/2602.02475: fetched. AgentRx abstract, 170 trajectories, 75% improvement.
- https://arxiv.org/abs/2607.18754: fetched. AgentDebugX abstract, toolkit and results.
- https://arxiv.org/abs/2402.08995: fetched. AgentLens abstract and page.
- https://arxiv.org/html/2402.08995v1: fetched. AgentLens views, LLM summarization, embeddings, SUS 67.5 and task times.
- https://arxiv.org/abs/2503.02068: fetched. AGDebugger abstract.
- https://arxiv.org/html/2503.02068v1: fetched. AGDebugger overview design and two-part user study.
- https://github.com/microsoft/agdebugger: fetched. AGDebugger source repository.
- https://api.github.com/repos/microsoft/agdebugger: fetched. MIT license, 78 stars, created 2025-01-29.
- https://arxiv.org/abs/2411.03455: fetched. Watson abstract, evaluation settings.
- https://arxiv.org/abs/2402.08967: fetched. Copilot for PRs study abstract, 18,256 PRs.
- https://arxiv.org/abs/2602.17084: fetched. Five-agent PR description study abstract.
- https://arxiv.org/abs/2601.04886: fetched. PR message-code inconsistency abstract and results.
- https://arxiv.org/abs/2401.17622: fetched, consulted but not included as an item. Commit messages with ChatGPT.
- https://github.com/OpenHands/trajectory-visualizer: fetched. README features, input methods, timeline colors and license note.
- https://api.github.com/repos/OpenHands/trajectory-visualizer: fetched. 54 stars, created 2025-02-27, no detected license.
- https://inspect.aisi.org.uk/: fetched. Framework overview, Inspect View, citation and agents.
- https://inspect.aisi.org.uk/log-viewer.html: fetched. Log viewer, sample tabs, filtering, live view and static bundle.
- https://api.github.com/repos/UKGovernmentBEIS/inspect_ai: fetched. 3,568 stars, MIT, created 2023-11-14.
- https://langfuse.com/docs/tracing: fetched, redirected to overview.
- https://langfuse.com/docs/observability/overview: fetched. Tracing overview, metrics and self-hosting.
- https://langfuse.com/docs/observability/data-model: fetched. Observations, traces, sessions and OpenTelemetry.
- https://api.github.com/repos/langfuse/langfuse: fetched. 38,798 stars, license "Other", created 2023-05-18.
- https://docs.langchain.com/langsmith/observability-concepts: fetched, redirected to llms-full.txt. Traces, threads, trajectories and limits.
- https://docs.langchain.com/langsmith/view-traces: fetched, redirected to llms-full.txt. Trajectory, Turns and Details views.
- https://arize.com/docs/phoenix: fetched through redirect from https://docs.arize.com/phoenix. Span tree, sessions, cost, ELv2 and PXI.
- https://api.github.com/repos/Arize-ai/phoenix: fetched. 12,716 stars, license "Other", created 2022-11-09.
- https://code.claude.com/docs/en/cli-reference: fetched through redirect from docs.claude.com. CLI commands, resume, output formats and from-pr.
- https://code.claude.com/docs/en/common-workflows: fetched through redirect. PR creation and resume workflow.
- https://code.claude.com/docs/en/sessions.md: fetched. JSONL storage, internal format warning, export, titles and compaction.
- https://learn.chatgpt.com/docs/cloud: fetched through redirect from developers.openai.com/codex/cloud. Codex Cloud summary, diff and PR flow.
- https://docs.github.com/api/article/body?pathname=/en/copilot/concepts/agents/coding-agent/about-coding-agent: fetched through curl, served the Copilot on GitHub article.
- https://docs.github.com/api/article/body?pathname=/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents: fetched through curl. Agents overview.
- https://docs.github.com/api/article/body?pathname=/en/copilot/how-tos/copilot-on-github/use-copilot-agents/manage-and-track-agents: fetched through curl. Session log, overview, commit links, sharing and querying.
- https://docs.github.com/api/article/body?pathname=/en/copilot/how-tos/copilot-on-github/copilot-for-github-tasks/create-a-pr-summary: fetched through curl. PR summary generation.
- https://docs.github.com/api/pagelist/en/free-pro-team@latest: fetched through curl. Used to locate Copilot documentation pages.
- https://docs.devin.ai/: fetched, redirected to llms-full.txt.
- https://docs.devin.ai/product-guides/session-insights: fetched, redirected to llms-full.txt, which contains the Session Insights page. Metrics, tabs, timeline colors and AI analysis.
- https://jules.google/docs/: fetched. Getting started and plan flow.
- https://jules.google/docs/running-tasks/: fetched. Activity feed, mini diff, final summary, runtime and line counts.

### Search result only or seen in search results, not used as a primary claim

- https://arxiv.org/bibtex/2505.08638: search result only. TRAIL bibliographic record.
- https://huggingface.co/datasets/PatronusAI/TRAIL: seen in the TRAIL abstract. Dataset link, not opened.
- https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis: search result only. Survey companion list.
- https://github.com/mingyin1/Agents_Failure_Attribution: seen in the Who&When abstract. Code link, not opened.
- https://dl.acm.org/doi/abs/10.1145/3706598.3713581: fetch blocked with HTTP 403. AGDebugger CHI DOI record.
- https://dl.acm.org/doi/10.1145/3706598.3713581: seen in the arXiv record as related DOI.
- https://conf.researchr.org/details/ase-2025/ase-2025-papers/148/Watson-A-Cognitive-Observability-Framework-for-the-Reasoning-of-LLM-Powered-Agents: search result only. Watson ASE 2025 listing.
- https://arxiv.org/html/2411.03455v2, https://arxiv.org/html/2411.03455v3: search results only. Watson versions.
- https://aclanthology.org/2025.emnlp-demos.15.pdf: linked from the ACL page, not opened.
- https://arxiv.org/html/2607.18754v1: search result only. AgentDebugX HTML.
- https://huggingface.co/papers/2602.06593 and https://dblp.org/rec/journals/corr/abs-2602-06593.html: search results only. AgentStepper records.
- https://docs.langchain.com/langsmith/observability: search result only. LangSmith overview.
- https://langfuse.com/docs/observability/features/sessions: seen as a link in fetched Langfuse docs, not opened.
- https://code.claude.com/docs/en/checkpointing.md, https://code.claude.com/docs/en/headless.md: seen as links in fetched Claude Code docs, not opened.
- https://developers.openai.com/codex/cloud: redirected to learn.chatgpt.com/docs/cloud.
- https://learn.chatgpt.com/docs/cloud?site_variant=chatgpt: search result snippet. Summary and diff wording.
- https://learn.chatgpt.com/docs/changelog: search result only.
- https://jules.google/docs/review-plan/: seen as a link in fetched Jules docs, not opened.
- https://docs.devin.ai/release-notes, https://docs.devin.ai/api-reference/v3/sessions/get-organizations-session-insights: search results only. Session Insights history and API analysis object.
- https://arxiv.org/html/2608.22004v1: search result only. Commit message generation with issue information, considered and not included.
- https://arxiv.org/html/2507.10906v1: search result only. Evaluating generated commit messages with LLMs, considered and not included.
- https://arxiv.org/html/2408.00921, https://arxiv.org/html/2509.01494v1, https://arxiv.org/html/2505.01120: search results only. PR description and review papers considered and not included.
- https://github.com/piyush295/agenttrace, https://github.com/xiaoqi-7/Agent-Tracing-Survey: search results only. Not included.
- https://arxiv.org/abs/2602.10133: search result only. AgentTrace structured logging, considered and not included.
- https://arxiv.org/abs/2603.14688: search result only. AgentTrace causal graph tracing, considered and not included.
- https://arxiv.org/abs/2608.14380: search result only. AgentRewind recoverable execution, considered and not included.

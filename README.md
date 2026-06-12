# Prompt Engineering for Claude Fable 5

## Executive guide

As of June 12, 2026, Claude Fable 5 is Anthropic’s most capable widely released model. Anthropic documents a 1M-token context window, up to 128k output tokens, always-on adaptive thinking, and no raw chain-of-thought return; only summarized or omitted thinking blocks are available. Anthropic’s own prompting guidance for Fable 5 is already separate from its older Claude guidance, which matters because Fable 5 behaves differently from earlier Opus and Sonnet generations in effort control, instruction following, long autonomous runs, memory use, and refusal handling. citeturn14view0turn15view0turn15view1turn7view0

If you want the shortest practical summary, use this operating rule set:

- Give Fable 5 **one primary mission**, not a bag of vaguely related asks. Anthropic repeatedly recommends clear, explicit instructions and measurable success criteria, and its Fable-specific guide says the model shines most on hard, well-specified work. citeturn33view0turn30view0turn7view0
- Put **stable role, boundaries, and quality bars** in the system prompt; put **task-specific data and the actual request** in user content. This pairs Anthropic’s role prompting advice with prompt-caching and long-context guidance. citeturn9view2turn21view0turn33view0
- For Claude specifically, use **XML-tagged sections** like `<goal>`, `<context>`, `<inputs>`, and `<output_schema>`. Anthropic explicitly recommends XML because it helps Claude parse mixed instructions, context, examples, and variable data unambiguously. citeturn9view1turn33view0
- For large corpora, place **long documents first** and the **query near the end**. Anthropic states that queries at the end improved response quality by up to 30% in tests for complex multi-document inputs. citeturn9view3turn9view4
- Use **few-shot examples sparingly but deliberately**: 3–5 relevant, diverse, structured examples are Anthropic’s stated sweet spot. citeturn9view0turn33view0
- Ask for **verification, evidence, and auditability**, not “show your full reasoning.” On Fable 5, prompts that ask the model to reproduce internal reasoning in the response can trigger the `reasoning_extraction` refusal category. citeturn8view0turn25search1turn35view0
- When building agents, start with the **simplest workflow that works**. Anthropic’s agent guidance repeatedly says simple composable workflows beat unnecessary framework complexity, and that many tasks do not need a fully autonomous agent. citeturn29view0turn29view1turn36view0
- Treat **context as finite even at 1M tokens**. Anthropic’s own context-engineering guidance warns that larger windows do not remove “context rot,” so long-running systems still need compaction, memory, and careful pruning. citeturn36view0turn21view0turn18search0turn27search3

The highest-confidence conclusion from the current evidence is that Claude Fable 5 rewards prompts that are **specific, structured, bounded, evidence-oriented, and minimally redundant**. It is more steerable than older Claude generations, but that does not mean “more text is better”; Anthropic’s newer guidance pushes in the opposite direction: fewer brittle rules, more explicit intent, better context curation, and clearer validation. citeturn7view0turn33view0turn36view0turn26view0

## How Claude Fable 5 interprets instructions

The safest way to talk about how Claude Fable 5 “thinks” is not to speculate about internal cognition, but to use Anthropic’s documented runtime behavior. Fable 5 uses always-on adaptive thinking, controlled primarily through the `effort` parameter; `thinking: {"type":"disabled"}` is not supported, and raw chain-of-thought is never returned. That means prompt design should focus on **problem framing, action guidance, evidence rules, and validation criteria**, rather than attempting to micromanage or extract internal reasoning. citeturn15view0turn15view1turn15view2

The prompt patterns that Anthropic says work best are clear, direct instructions; relevant context or motivation; few-shot examples; XML-structured sections; explicit role setting; and explicit output formatting. For Fable 5 specifically, Anthropic adds that short, high-level steering is often enough because instruction following is strong: a brief brevity instruction can work better than prescribing every undesirable behavior individually. That is a notable Claude-specific shift from older generations, where users often over-specified prompts to compensate for weaker steerability. citeturn33view0turn8view0

The structures Fable 5 appears to follow most reliably are the ones that reduce ambiguity at parse time: a role sentence, one primary goal, tagged context, tagged inputs, clear constraints, an explicit output schema, and a final validation rule. Anthropic’s XML-tag recommendation and “be clear and direct” guidance make this especially strong for Claude. Anthropic’s separate skill-authoring guidance points in the same direction: concise instructions, the right “degree of freedom,” and avoiding brittle hardcoded logic. citeturn9view1turn33view0turn26view0turn36view0

Long context is a strength, but not a license to dump everything into the prompt. Anthropic gives Fable 5 a 1M-token context window and recommends compaction for conversations that approach limits. At the same time, Anthropic’s context-engineering post warns that large contexts still suffer from diminishing returns and “context rot,” so the best practice is to keep only the smallest high-signal set of tokens in view, place long data first, keep the query near the end, and ask Claude to ground long-document answers in extracted quotes before synthesizing. citeturn5view3turn33view0turn36view0turn18search0turn27search3

Fable 5 handles multiple objectives better than older models, and Anthropic explicitly says it navigates ambiguity and multi-threaded requests well. Even so, the most reliable pattern is to encode one **primary objective** and then order the others as **constraints or secondary goals**, because Anthropic’s prompt guidance and evaluation guidance both emphasize clarity, explicit success criteria, and real-task alignment. This is partly an inference from the documentation, but it is the most consistent synthesis of Anthropic’s own recommendations. citeturn7view0turn33view0turn30view0

Examples, rules, and constraints all work on Claude, but they work best when they are **relevant, diverse, and not overly prescriptive**. Anthropic recommends 3–5 examples, warns against stuffing prompts with every edge case, and says older, too-prescriptive instructions can actually degrade Fable 5 output. For constraints, Anthropic’s Fable-specific advice is to state the boundaries directly, especially around actions the model should not take unless explicitly asked, such as destructive operations or unsolicited edits. citeturn9view0turn7view0turn36view0

Fable 5’s main strengths, according to Anthropic’s own launch and prompting material, are long-horizon autonomy, first-shot correctness on well-specified complex tasks, strong code review/debugging, enterprise knowledge work, vision, and more dependable delegation to parallel subagents. Its main limitations are equally important: high effort can lead to over-elaboration or unrequested cleanup, the model can occasionally take unrequested actions, long runs need grounded progress reporting to avoid fabricated status claims, and certain domains or request types can trigger classifier refusals, including `reasoning_extraction`. Anthropic also notes rare cases of early stopping or context-budget concern during very long sessions. citeturn7view0turn8view0turn34view1turn35view0

## Anatomy of an ideal prompt

**Main objective.** Purpose: define the single mission that determines success or failure. Good example: “Primary objective: diagnose the flaky CI failure and propose the smallest code change that restores a stable green build.” Bad example: “Review the repo, improve the code, redesign the architecture, fix bugs, and write docs.” Impact: Claude follows one sharply-scoped mission more reliably than a bundle of loosely related asks, and Anthropic’s evaluation guidance says success criteria should be specific and measurable. citeturn33view0turn30view0

**Relevant context.** Purpose: explain why the task matters and what larger decision or workflow it supports. Good example: “This analysis will be used in an architecture review tomorrow; optimize for defensible tradeoffs and implementation realism.” Bad example: “Analyze this.” Impact: Anthropic explicitly says Claude performs better when it knows the reason behind the request and when relevant context is provided instead of assumed. citeturn33view0turn8view0

**Input data.** Purpose: separate raw material from instructions so the model does not confuse evidence with policy. Good example: “`<documents>...</documents>` followed by `<request>Compare the proposals.</request>`.” Bad example: pasting raw documents inline with instructions and examples mixed together. Impact: Anthropic recommends XML-tagged separation and, for long inputs, putting long-form data first and the query later. citeturn9view1turn9view3turn33view0

**Constraints.** Purpose: define what the model must avoid, what it may do, and when it must stop or ask. Good example: “Do not refactor unrelated modules. Do not change external behavior. Ask only before destructive or irreversible actions.” Bad example: “Be careful.” Impact: Anthropic’s Fable guidance shows that explicit boundary statements reduce unrequested actions and risky overreach. citeturn8view0turn10view4

**Success criteria.** Purpose: translate “good output” into testable conditions. Good example: “A successful answer identifies the root cause, cites the failing files or logs, proposes one minimal fix, and lists remaining risks.” Bad example: “Make it great.” Impact: Anthropic’s evaluation guidance says good success criteria are specific, measurable, achievable, and relevant; without them, prompt iteration becomes guesswork. citeturn30view0

**Output structure.** Purpose: specify the exact shape of the response. Good example: “Return: summary, evidence, recommendation, risks, next actions.” Bad example: “Explain what you found.” Impact: Anthropic’s consistency guidance says precise output formatting materially improves reliability, and structured outputs are the right answer when you need guaranteed JSON schema compliance. citeturn23view0turn31view0

**Desired examples.** Purpose: demonstrate the target style, level of detail, and completion standard. Good example: three to five examples wrapped in `<examples>` and `<example>` tags, covering normal and edge cases. Bad example: one toy example that looks nothing like the real task. Impact: Anthropic explicitly calls examples one of the most reliable steering methods and recommends 3–5 relevant, diverse examples for best results. This is also consistent with general few-shot prompting research. citeturn9view0turn33view0turn27search0

**Undesired examples.** Purpose: define the boundary of unacceptable outputs, especially when the failure mode is habitual. Good example: “Undesired: generic best-practice essay, hidden assumptions, or speculative claims without evidence.” Bad example: no anti-examples at all when your use case has recurring failure patterns. Impact: Anthropic emphasizes explicit boundaries and telling Claude what outcome you do want rather than relying only on prohibitions; in practice, negative examples are best used as boundary-setting paired with the preferred alternative, not as the only instruction. citeturn8view0turn33view0

**Expected reasoning process.** Purpose: shape the work pattern without demanding a hidden-reasoning transcript. Good example: “First identify the governing facts, then compare options, then validate the recommendation against the constraints. Return conclusions, assumptions, and validation results; do not return internal chain-of-thought.” Bad example: “Show every step of your internal reasoning.” Impact: Anthropic recommends self-checking and multi-step reasoning where useful, but Fable 5 can refuse prompts that ask it to reproduce internal reasoning text. citeturn11view0turn8view0turn35view0

**Response validation criteria.** Purpose: force the answer through a final audit before completion. Good example: “Before finishing, verify that every recommendation is supported by evidence from the provided materials and that the final response matches the required schema.” Bad example: no validation instruction. Impact: Anthropic recommends self-checking, code-based or rubric-based evals, and even quote-backed claim verification for hallucination reduction. Validation is one of the highest-leverage prompt additions for analytical and technical work. citeturn11view0turn24search0turn30view0

## Recommended framework and master template

The most reusable Claude-native framework is: **Role, Goal, Context, Inputs, Constraints, Method, Quality Gates, Output Schema**. This combines Anthropic’s strongest recurring advice: role prompting, direct objective setting, context/motivation, XML sectioning, explicit boundaries, self-checks, and precise output formatting. For long-context tasks, put the heavy source material early and the actual request later. For API use, keep stable role and rules in the system prompt and variable inputs in user messages so you can reuse them with prompt caching. citeturn33view0turn9view1turn21view0

```xml
<role>
You are [specific expert role].
</role>

<goal>
Primary objective: [single clearly-scoped mission].
</goal>

<context>
Why this matters: [decision, workflow, deadline, stakeholder, or downstream use].
Relevant background: [only the facts Claude truly needs].
</context>

<inputs>
<input_1>[data, document, code, issue description, repo notes]</input_1>
<input_2>[optional additional evidence]</input_2>
</inputs>

<constraints>
- Stay within scope: [scope boundary].
- Do not do: [forbidden behaviors].
- If evidence is insufficient, say so explicitly.
- If an action would be destructive, irreversible, or externally visible, stop and ask first.
</constraints>

<method>
- Interpret the task against the stated objective and constraints.
- Identify the most relevant facts first.
- If there are multiple options, compare them against the success criteria.
- Prefer the simplest solution that satisfies the objective.
- Do not expose internal chain-of-thought; return concise reasoning summaries, assumptions, and evidence instead.
</method>

<quality_gates>
Before finishing, verify that:
1. the response directly answers the main objective;
2. every important claim is grounded in the provided inputs or clearly labeled as an inference;
3. the output follows the required structure exactly;
4. unresolved risks, assumptions, and missing information are explicit.
</quality_gates>

<output_schema>
[define exact sections, JSON schema, or tool schema]
</output_schema>
```

This is the master prompt template I would actually recommend for Claude Fable 5 in serious production use:

```xml
<role>
You are a senior [software engineer / architect / researcher / product strategist] working in a high-trust professional environment.
Your default behavior is precise, grounded, and execution-oriented.
</role>

<goal>
Your primary objective is to complete the following mission:
[INSERT ONE MISSION]
</goal>

<context>
This work supports: [INSERT PROJECT / DECISION / DELIVERABLE].
Audience: [INSERT WHO WILL USE THE OUTPUT].
Why it matters: [INSERT CONSEQUENCE OF GETTING IT RIGHT OR WRONG].
</context>

<inputs>
<source_materials>
[INSERT CODE, DOCUMENTS, ISSUE TEXT, REQUIREMENTS, LOGS, NOTES, OR LINKS]
</source_materials>

<known_facts>
[INSERT FACTS THAT SHOULD BE TREATED AS ESTABLISHED]
</known_facts>

<open_questions>
[INSERT QUESTIONS OR AMBIGUITIES, IF ANY]
</open_questions>
</inputs>

<constraints>
- Stay focused on the primary objective.
- Do not add features, refactor unrelated areas, or broaden scope without explicit justification.
- Do not invent facts, files, APIs, or repository details you have not verified.
- If information is missing, say exactly what is missing and how it affects the answer.
- For risky, destructive, irreversible, or externally visible actions, stop and request confirmation.
- Optimize for correctness, clarity, and decision usefulness over verbosity.
</constraints>

<method>
1. Determine what success looks like for this exact task.
2. Identify the smallest set of facts needed to produce a correct answer.
3. Separate facts from assumptions.
4. If alternatives exist, compare them using the stated constraints and success criteria.
5. Prefer the simplest adequate solution.
6. Before finalizing, run a verification pass against the quality gates.
7. Do not return internal chain-of-thought; return concise rationale, evidence, and validation results.
</method>

<quality_gates>
Your answer is not complete unless it:
- directly solves or advances the stated mission;
- clearly distinguishes verified facts, inferences, and unknowns;
- includes evidence or references to the inputs for major claims;
- calls out risks, tradeoffs, and blockers;
- follows the output schema exactly.
</quality_gates>

<output_schema>
Return exactly this structure:

<summary>
[2-5 sentences with the main answer first]
</summary>

<findings>
[the most important verified facts]
</findings>

<analysis>
[concise reasoning, tradeoffs, and assumptions]
</analysis>

<recommendation>
[clear recommended action or decision]
</recommendation>

<risks_and_unknowns>
[open risks, missing evidence, or unresolved ambiguities]
</risks_and_unknowns>

<next_actions>
[concrete next steps, only if useful]
</next_actions>
</output_schema>

<undesired_output>
Do not return:
- vague general advice disconnected from the inputs;
- speculative claims presented as facts;
- unnecessary formatting or bloated checklists;
- internal chain-of-thought transcripts;
- scope creep disguised as “helpful improvements.”
</undesired_output>
```

If you need machine-readability, do not rely on prose instructions alone. Anthropic’s structured outputs constrain Claude to a JSON schema and guarantee valid, parseable output; for tool calls, `strict: true` gives exact schema conformance on tool names and inputs. That is Claude-specific and should be preferred over “please output valid JSON” prompting whenever downstream automation depends on shape correctness. citeturn31view0turn32view0turn23view0

## Advanced techniques and anti-patterns

**Few-shot prompting — generic, strongly supported on Claude.** Use 3–5 relevant, diverse examples in `<examples>` tags when you need tighter control over tone, structure, or edge-case handling. Anthropic calls examples one of the most reliable steering mechanisms, and general few-shot research supports the same conclusion. citeturn9view0turn33view0turn27search0

**XML tags — Claude-specific best practice.** Anthropic explicitly recommends XML tagging because Claude handles mixed instructions, context, examples, and variable inputs more reliably when they are sectioned and nested clearly. citeturn9view1turn33view0

**Structured outputs — Claude-specific operational control.** Use structured outputs instead of prompt-only JSON forcing whenever parser safety matters, such as agents, automations, pipelines, or repositories that produce artifacts consumed by code. citeturn31view0turn23view0

**Multi-stage prompting — generic, especially useful when you need observability.** Anthropic says Claude can handle many multi-step tasks internally, but explicit chaining still helps when you need to inspect intermediate results or enforce a pipeline. The standard pattern is draft, review against criteria, then revise. citeturn10view2turn23view0

**Self-review — generic, highly recommended.** Anthropic explicitly recommends adding a final self-check such as “Before you finish, verify your answer against [criteria].” For factual work, hallucination guidance also recommends quote verification or claim-auditing. citeturn11view0turn24search0

**Critique-and-revise — generic, with strong evidence.** Anthropic’s chaining guidance and the Self-Refine literature both support iterative feedback loops. In practice, use a separate critique pass when quality matters more than latency, especially for architecture, strategy, or documentation. citeturn10view2turn28search0

**Planning before execution — generic, but adapt it for Fable 5.** For long or ambiguous tasks, ask for a brief work plan or decision framework, not a transcript of inner reasoning. Anthropic notes that Fable 5 can overplan on ambiguous tasks and advises instructions like “When you have enough information to act, act.” citeturn7view0turn8view0

**Context compression — Claude-specific implementation pattern.** Anthropic recommends compaction for near-limit conversations and describes structured note-taking or memory files as a core long-horizon technique. For Fable 5, a good prompt system often pairs a stable operating prompt with memory files such as `NOTES.md`, `DECISIONS.md`, or `progress.md`. citeturn5view3turn36view0turn8view0

**Long-context management — Claude-specific tuning.** Put long data first, query later, quote before synthesis, avoid explicit token countdowns in the harness, and prefer just-in-time retrieval or references over shoving entire corpora into context. Anthropic’s context-engineering guidance strongly favors minimal, high-signal context over maximal context. citeturn33view0turn8view0turn36view0

**Agent-oriented prompting — Claude-specific in practice.** Anthropic recommends starting with the simplest workflow possible, using agents only when the task is open-ended enough to require dynamic tool use and flexible control. For agents, define tool contracts clearly, state when subagents are appropriate, and require grounded progress claims against tool evidence. citeturn29view1turn29view2turn8view0turn32view0

The anti-patterns that most often reduce output quality are the mirror image of the guidance above:

- **Multiple conflicting objectives.** Claude may handle ambiguity better than older models, but performance is still best when one mission is primary and everything else is a constraint or secondary criterion. citeturn7view0turn30view0
- **Missing success criteria.** If success is not testable, prompt iteration becomes subjective and brittle. citeturn30view0
- **Insufficient context.** Anthropic explicitly says Claude behaves like a brilliant new employee without local norms or workflow knowledge; do not assume hidden context. citeturn33view0
- **Too much badly organized context.** Context engineering exists precisely because more tokens can reduce recall and precision; long context still needs curation. citeturn36view0turn18search0turn27search3
- **Undefined output formats.** If you do not specify the output shape, consistency drops; when schema matters, structured outputs are safer than prose instructions. citeturn23view0turn31view0
- **Ambiguous instructions like “be smart,” “be careful,” or “make it better.”** Anthropic strongly recommends direct, explicit wording over vague aspiration. citeturn33view0
- **Requests to reveal internal reasoning.** On Fable 5, this can trigger `reasoning_extraction` refusal. Ask for concise rationale, evidence, validation, assumptions, or summarized thinking blocks instead. citeturn15view2turn35view0
- **Over-prompting from older Claude habits.** Anthropic specifically warns that overly prescriptive legacy scaffolding can degrade Fable 5 performance. citeturn8view0
- **Unbounded autonomy.** Without boundaries, Claude can take unrequested actions or over-engineer. Anthropic recommends explicit reversibility and safety boundaries. citeturn8view0turn10view4turn12view0
- **Non-verifiable asks.** Research, coding, and agent tasks improve when the model can test, cite, inspect, or compare outputs against a rubric. Anthropic’s evaluation and agent guidance both emphasize objective feedback loops. citeturn30view0turn29view2

## Real-world use cases and fully completed examples

For most practical work, the right move is not “always build an agent.” Anthropic recommends using the simplest system that solves the task: single-call prompting with retrieval and examples for well-bounded work; workflows for inspectable multi-step tasks; and autonomous agents only for open-ended problems that need dynamic tool use over many steps. citeturn29view1turn29view2turn36view0

Here is how I would optimize the master template for your requested use cases:

- **Software development.** Add explicit scope protection: smallest working change, no unrelated refactors, verify with tests, and summarize the diff and risk surface. citeturn8view0turn12view0
- **Systems architecture.** Require tradeoff analysis, decision horizon, ADR-style output, assumptions, migration path, and rollback conditions. Anthropic’s evaluation framing makes this more auditable. citeturn30view0turn24search0
- **Code review.** Instruct Claude to investigate before answering, cite files or code regions, classify findings by severity, and avoid speculative claims about unopened code. citeturn12view0
- **Strategic planning.** Define decision owner, time horizon, objective function, constraints, and confidence levels; use critique-and-revise if the stakes are high. citeturn30view0turn28search0
- **AI agent creation.** Specify workflow vs agent, tool boundaries, memory design, stop conditions, and how progress claims must be grounded in tool outputs. citeturn29view1turn29view2turn8view0turn36view0
- **Technical research.** Require source verification, competing hypotheses, confidence calibration, and explicit unknowns. Anthropic gives this pattern directly for research tasks. citeturn11view0turn12view0
- **Process automation.** Prefer structured outputs or strict tool use, define retries and failure states, and separate business rules from variable inputs. citeturn31view0turn32view0
- **Documentation production.** Specify audience, document type, reusable structure, acceptance criteria, and validation against the source materials. Use examples when house style matters. citeturn23view0turn9view0
- **GitHub project analysis.** Ask for repository map, hotspots, dependency risks, open questions, likely leverage points, and evidence from code, issues, and history; do not let tests alone define correctness. citeturn12view0turn29view2
- **Product management.** Require problem framing, user segments, constraints, success metrics, dependencies, and decision-ready recommendations rather than brainstorm sprawl. citeturn30view0turn33view0

Below are three fully completed prompts that fit your profile.

**Completed example for repository analysis and evolution**

Recommended settings if you are using the API: `effort=high`; use tools or repo access if available; for large repositories, keep stable operating instructions in `system` and source materials in `user`; if you need machine-readable output, pair this with structured outputs. Anthropic’s own guidance supports `high` as the default for Fable 5, strong investigation-before-answering behavior, and schema or tool enforcement when downstream automation matters. citeturn8view0turn31view0turn32view0

```xml
<role>
You are a senior software engineer and repository strategist specializing in JavaScript/TypeScript systems, refactoring, maintainability, and long-term codebase evolution.
</role>

<goal>
Primary objective: analyze this repository and produce a prioritized evolution plan that improves correctness, maintainability, architecture clarity, delivery speed, and future AI-agent operability.
</goal>

<context>
This repository is part of a long-term engineering effort. The output must help a technical owner decide what to improve next and why.
Optimize for real leverage, not generic best practices.
</context>

<inputs>
<repository_context>
[PASTE REPO TREE, README, KEY FILES, OPEN ISSUES, ARCHITECTURE NOTES, OR GIVE TOOL ACCESS]
</repository_context>
</inputs>

<constraints>
- Do not speculate about files or architecture you have not inspected.
- Do not recommend rewrites unless there is strong evidence.
- Distinguish clearly between verified findings, inferences, and unknowns.
- Prefer the smallest set of high-leverage changes that unlocks long-term improvement.
- Do not let passing tests alone define architectural quality.
</constraints>

<method>
- Map the repository structure and identify the main subsystems.
- Identify hotspots: coupling, dead abstractions, deploy risk, flaky test zones, stale dependencies, hidden ownership, repeated logic, and automation blockers.
- Evaluate repository readiness for AI-assisted development and agent-based workflows.
- Produce a staged evolution plan: now, next, later.
- Before finishing, verify that every recommendation is tied to a specific repository signal.
- Return concise rationale and evidence, not internal chain-of-thought.
</method>

<output_schema>
Return exactly:
1. Executive summary
2. Repository map
3. High-confidence findings
4. Top risks
5. Top leverage opportunities
6. Recommended roadmap
   - Now
   - Next
   - Later
7. AI-agent readiness assessment
8. Unknowns that require more inspection
</output_schema>
```

Why it works: it combines Claude-native structure, explicit grounding rules, a single mission, verification, and a staged roadmap that is easy to act on. It also directly addresses Anthropic’s documented failure modes in coding: hallucinating unopened code, over-engineering, and optimizing for tests instead of general correctness. citeturn33view0turn12view0turn30view0

**Completed example for systems architecture**

Recommended settings: `effort=high` for most architecture work and `xhigh` only when the decision is exceptionally high-consequence or technically novel. Anthropic documents `high` as the default for most Fable 5 work and warns that excessive effort can cause unnecessary exploration if the task is routine. citeturn8view0turn17search8

```xml
<role>
You are a principal systems architect focused on scalable backend systems, distributed design, reliability, and migration strategy.
</role>

<goal>
Primary objective: evaluate the target architecture decision and recommend the best option for implementation within the stated constraints.
</goal>

<context>
This output will be used to make a real architecture decision. Optimize for technical accuracy, explicit tradeoffs, migration feasibility, and operational realism.
</context>

<inputs>
<current_state>
[CURRENT ARCHITECTURE, BOTTLENECKS, NON-FUNCTIONAL REQUIREMENTS]
</current_state>

<decision_space>
[OPTIONS BEING CONSIDERED]
</decision_space>

<constraints_and_priorities>
[TEAM SIZE, DEADLINE, BUDGET, RELIABILITY TARGETS, SECURITY, COMPLIANCE, PERFORMANCE]
</constraints_and_priorities>
</inputs>

<constraints>
- Recommend one primary option unless the evidence is genuinely inconclusive.
- Do not produce a vague survey of possibilities.
- Make tradeoffs explicit.
- If an option depends on an assumption, state the assumption.
</constraints>

<method>
- Define what success means for this architecture decision.
- Evaluate each option against scalability, complexity, migration risk, observability, operability, developer productivity, and cost.
- Surface the major failure modes and rollback implications.
- Before finishing, check that the recommendation follows from the stated priorities rather than generic preference.
</method>

<output_schema>
Return:
<summary>[decision in plain English]</summary>
<decision>[recommended option]</decision>
<why>[main supporting arguments]</why>
<tradeoffs>[explicit costs and downsides]</tradeoffs>
<migration_path>[practical adoption sequence]</migration_path>
<risk_register>[top implementation and operational risks]</risk_register>
<assumptions>[assumptions that could change the answer]</assumptions>
<metrics_to_watch>[post-implementation validation metrics]</metrics_to_watch>
```

Why it works: Fable 5 is documented as especially strong at enterprise workflows, ambiguity navigation, and long-horizon reasoning, but Anthropic also warns against letting it produce exhaustive surveys when a recommendation is needed. This prompt pushes it toward a decision-ready output rather than exploratory sprawl. citeturn7view0turn8view0

**Completed example for AI agent creation and automation**

Recommended settings: start with a workflow unless open-ended decision-making is truly required; if you do use an agent, define tool contracts clearly, require grounded progress claims, and add memory plus compaction patterns for long runs. Anthropic’s agent and context-engineering guidance strongly supports this design. citeturn29view1turn29view2turn36view0turn8view0

```xml
<role>
You are an AI systems designer specializing in Claude-based agents, tool orchestration, memory design, and workflow automation.
</role>

<goal>
Primary objective: design the best Claude Fable 5-based solution for this automation problem, choosing between a single prompt, a workflow, or an autonomous agent.
</goal>

<context>
The solution will be used in production. Optimize for reliability, observability, maintainability, grounded decisions, and cost-aware autonomy.
</context>

<inputs>
<automation_problem>
[DESCRIBE THE BUSINESS OR ENGINEERING TASK]
</automation_problem>

<available_tools>
[LIST TOOLS, APIS, MCP SERVERS, FILE ACCESS, SEARCH, CODE EXECUTION]
</available_tools>

<operating_constraints>
[LATENCY, COST, HUMAN APPROVAL REQUIREMENTS, DATA SENSITIVITY, FAILURE TOLERANCE]
</operating_constraints>
</inputs>

<constraints>
- Recommend the simplest architecture that meets the goal.
- Use an autonomous agent only if the task is open-ended enough to justify dynamic tool use.
- Define when human approval is required.
- Do not assume perfect tools or perfect context.
</constraints>

<method>
- First decide whether this should be a single call, workflow, or agent.
- If workflow or agent is recommended, define tools, memory, validation, stop conditions, and failure handling.
- Specify how progress claims must be grounded in tool results.
- Include context management: retrieval, note-taking, and compaction strategy.
- Before finishing, verify that the proposed design is auditable and practical to implement.
</method>

<output_schema>
Return:
1. Recommended pattern: single prompt / workflow / agent
2. Why this pattern is appropriate
3. System design
4. Tool design requirements
5. Memory and context strategy
6. Human approval checkpoints
7. Validation and monitoring plan
8. Failure modes and mitigations
9. Minimal implementation plan
</output_schema>
```

Why it works: it reflects Anthropic’s strongest current stance on agents: start simple, separate workflows from agents, use tools and memory intentionally, and ground progress in the environment rather than in purely verbal self-reports. citeturn29view1turn29view2turn36view0turn8view0

## Recommendations for your profile

Given your profile of software development, systems architecture, AI agent creation, automation, complex long-term projects, and repository evolution, the best default operating model is **three-pass prompting** rather than one giant prompt. Pass one is **scoping**: define the objective, constraints, and success criteria. Pass two is **execution**: solve the problem or generate the artifact. Pass three is **validation**: review the output against a rubric or schema. This pattern matches Anthropic’s evaluation guidance, chaining guidance, and agent guidance, and it fits domains like software and architecture where quality can often be checked objectively. citeturn30view0turn10view2turn29view2

Your ideal default prompt model is therefore:

```xml
<role>You are my senior engineering copilot for software systems, architecture, automation, and AI agents.</role>
<goal>Complete one clearly defined technical mission at a time.</goal>
<context>This work belongs to a long-term project, so optimize for maintainability, decision quality, and future iteration.</context>
<constraints>
- Smallest correct solution first
- No speculation about uninspected artifacts
- No unrelated refactors
- Explicit risks, unknowns, and assumptions
- Validate before finalizing
</constraints>
<method>
1. Clarify success criteria from the task.
2. Inspect only the high-signal evidence needed.
3. Produce the result.
4. Run a final audit against correctness, scope, and maintainability.
</method>
<output_schema>
summary → findings → recommendation → risks/unknowns → next actions
</output_schema>
```

Why it works for you: your use cases are mostly **verifiable** and **long-lived**. Anthropic specifically highlights coding agents as strong fits because tests, artifacts, and repository state create objective feedback loops; architecture and strategic work also benefit from explicit rubrics, tradeoff analysis, and critique-revise loops. Your profile also benefits unusually strongly from memory files, repo notes, and prompt caching because you will reuse a stable operating frame across many related sessions. citeturn29view2turn30view0turn21view0turn8view0

A practical daily workflow for Claude Fable 5 looks like this:

- **Morning scoping pass.** Define one mission, decision owner, constraints, and a concrete success rubric before doing any execution work. If the task is document-heavy, organize the corpus first and place the question at the end. citeturn30view0turn33view0
- **Main execution pass.** Run the master prompt at `high` effort for technical work, keeping the context tight and evidence-oriented. For repo work, require “investigate before answering” and forbid unrelated refactors. citeturn8view0turn12view0
- **Validator pass.** Ask Claude to review its own output against a rubric, schema, or acceptance test. For machine-consumed outputs, use structured outputs or strict tool use rather than trusting prose-format compliance. citeturn30view0turn31view0turn32view0
- **Long-horizon continuity.** Persist project facts in external notes such as `DECISIONS.md`, `progress.md`, or one-lesson-per-file memory notes. Use compaction or summaries instead of dragging full old conversations forward forever. citeturn8view0turn36view0turn5view3
- **Agent escalation only when justified.** If the task becomes open-ended, tool-heavy, and too variable for a fixed pipeline, move from single-call prompting to a workflow, then to an agent only if needed. citeturn29view1turn29view2

Use this validation checklist to decide whether a prompt is truly optimized:

- [ ] Does it contain **one primary objective** and not several competing missions? citeturn33view0turn30view0
- [ ] Does it explain **why** the task matters and who the output is for? citeturn33view0turn8view0
- [ ] Are **inputs** clearly separated from **instructions**? citeturn9view1turn33view0
- [ ] Are the **constraints** explicit, especially around scope, reversibility, and speculation? citeturn8view0turn10view4
- [ ] Are the **success criteria** specific and measurable? citeturn30view0
- [ ] Is the **output schema** fully specified, and if machine-readability matters, backed by structured outputs or strict tool use? citeturn23view0turn31view0turn32view0
- [ ] If examples are used, are there **3–5 relevant, diverse examples**, not one toy sample or a giant laundry list? citeturn9view0turn36view0
- [ ] Does the prompt ask for **evidence, validation, or self-checking** instead of raw chain-of-thought? citeturn11view0turn24search0turn35view0
- [ ] For long context, does it keep only **high-signal material**, place long data early, and put the actual request near the end? citeturn33view0turn36view0
- [ ] For agentic work, is the design choosing the **simplest viable pattern** and defining memory, tools, and stop conditions clearly? citeturn29view1turn29view2turn36view0

One limitation is worth stating plainly: Claude Fable 5 launched on June 9, 2026, so some of the strongest public claims about its superiority still come from Anthropic’s own docs, Anthropic engineering guidance, and early partner reports rather than broad independent replication. The practical recommendations in this guide are high-confidence because they align across multiple Anthropic sources, but some benchmark and capability comparisons should still be treated as early-release evidence rather than settled consensus. citeturn34view1turn14view0turn7view0

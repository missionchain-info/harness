---
name: harness
description: "Build and configure a harness. A meta-skill that defines specialized agents and generates the skills those agents use. Use it: (1) when asked to 'build a harness', 'set up a harness', 'configure a harness' (Vietnamese: 'xây dựng harness', 'cấu hình harness'); (2) for 'harness design', 'harness engineering', 'design an agent team' requests (Vietnamese: 'thiết kế harness', 'thiết kế đội agent'); (3) when standing up a harness-based automation system for a new domain/project; (4) when reconfiguring or extending an existing harness ('extend the harness', Vietnamese: 'mở rộng harness'); (5) for operations/maintenance of an existing harness — 'harness audit', 'harness check', 'harness status', 'sync agents/skills' (Vietnamese: 'kiểm tra harness', 'đồng bộ agent/skill')."
---

# Harness — Agent Team & Skill Architect

A meta-skill that configures a harness tailored to a domain/project, defines the role of each agent, and generates the skills those agents will use.

**Core principles:**
1. Generate agent definitions (`.claude/agents/`) and skills (`.claude/skills/`).
2. **Use an agent team as the default execution mode.**
3. **Register a harness pointer in CLAUDE.md.** — Record only a minimal pointer (trigger rules + change log) so the orchestrator skill triggers in a new session.
4. **A harness is an evolving system, not a fixed artifact.** — After every run, incorporate feedback and continuously update the agents, skills, and CLAUDE.md.

## Workflow

### Phase 0: Status Audit

When the harness skill triggers, the very first step is to check the status of the existing harness.

1. Read `project/.claude/agents/`, `project/.claude/skills/`, and `project/CLAUDE.md`
2. Branch the execution mode based on the status:
   - **New build**: The agents/skills directories are missing or empty → run the full flow starting from Phase 1
   - **Extending an existing harness**: A harness already exists and a new agent/skill is requested → run only the Phases required by the Phase Selection Matrix below
   - **Operations/maintenance**: An audit, fix, or sync request for an existing harness → move to the Phase 7-5 operations/maintenance workflow

   **Phase Selection Matrix (when extending an existing harness):**
   | Change type | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 | Phase 6 |
   |----------|---------|---------|---------|---------|---------|---------|
   | Add agent | Skip (reuse Phase 0 results) | Placement decision only | Required (incl. 3-0) | If a dedicated skill is needed (incl. 4-0) | Modify orchestrator | Required |
   | Add/modify skill | Skip | Skip | Skip | Required (incl. 4-0) | If wiring changes | Required |
   | Architecture change | Skip | Required | Only affected agents (incl. 3-0) | Only affected skills (incl. 4-0) | Required | Required |
3. Cross-check the existing agent/skill list against the CLAUDE.md record to detect drift
4. Summarize the audit results to the user and confirm the execution plan

### Phase 1: Domain Analysis
1. Identify the domain/project from the user request
2. Identify the core task types (generation, verification, editing, analysis, etc.)
3. Based on the Phase 0 audit results, analyze conflicts/overlaps with existing agents/skills
4. Explore the project codebase — identify the tech stack, data models, and key modules
5. **Detect the user's expertise level** — infer their technical level from contextual cues in the conversation (the terminology they use, the depth of their questions), and adjust the communication tone accordingly. Do not use terms like "assertion" or "JSON schema" without explanation for users with little coding experience.

### Phase 2: Team Architecture Design

#### 2-1. Execution Mode Selection

**The agent team is the top-priority default.** Whenever two or more agents collaborate, always consider an agent team first. Team members self-coordinate through direct communication (SendMessage) and a shared task list (TaskCreate); sharing findings, debating conflicts, and covering gaps raise the quality of the result.

| Mode | When to use | Characteristics |
|------|----------|------|
| **Agent team** (default) | Two or more collaborate, real-time coordination/feedback exchange is needed, intermediate outputs are cross-referenced | Self-coordinates via `TeamCreate` + `SendMessage` + `TaskCreate` |
| **Sub-agent** (alternative) | Single-agent work, returning only the result to main is enough, team communication overhead would be excessive | Call the `Agent` tool directly; parallelize with `run_in_background` |
| **Hybrid** | When each Phase has different characteristics — e.g., parallel collection (sub) → consensus-based integration (team) | Mix team/sub per Phase |

**Decision order:**
1. First check whether the design is feasible as an agent team — the default when two or more agents are involved
2. Choose sub-agents only when team communication is structurally unnecessary (result handoff only) and the team overhead outweighs the benefit
3. If Phase characteristics differ markedly, consider a hybrid — specify each Phase's execution mode in the orchestrator

> See "Execution modes" in `references/agent-design-patterns.md` for the detailed comparison table and per-pattern decision tree.

#### 2-2. Architecture Pattern Selection

1. Decompose the work into areas of expertise
2. Decide the agent team structure (see `references/agent-design-patterns.md` for architecture patterns)
   - **Pipeline**: Sequentially dependent tasks
   - **Fan-out/Fan-in**: Parallel independent tasks
   - **Expert Pool**: Context-dependent selective invocation
   - **Producer-Reviewer**: Quality review after generation
   - **Supervisor**: A central agent manages state and dynamically distributes work
   - **Hierarchical Delegation**: A higher-level agent recursively delegates to lower ones

#### 2-3. Agent Separation Criteria

Judge along four axes: expertise, parallelism, context, and reusability. See "Agent separation criteria" in `references/agent-design-patterns.md` for the detailed criteria table. Overlap and reuse review against existing agents is covered in Phase 3-0.

### Phase 3: Agent Definition Generation

#### 3-0. Existing Agent Overlap Review

Before creating a new agent, check for overlap with the existing agents in `project/.claude/agents/`. When a harness is built repeatedly, agents with overlapping roles tend to accumulate under different names.

> See "Agent reuse design" in `references/agent-design-patterns.md` for the overlap classification criteria and reuse design.

**Every agent must be defined as a `project/.claude/agents/{name}.md` file.** Putting a role directly into the Agent tool's prompt without an agent definition file is prohibited. Reasons:
- The agent definition must exist as a file to be reusable in the next session
- The team communication protocol must be specified to guarantee collaboration quality between agents
- The core value of a harness is the separation of the agent (who) and the skill (how)

Even when using a built-in type (`general-purpose`, `Explore`, `Plan`), still create the agent definition file. Specify the built-in type via the Agent tool's `subagent_type` parameter, and put the role, principles, and protocol in the agent definition file.

**Model setting:** Every agent uses `model: "opus"`. When calling the Agent tool, always specify the `model: "opus"` parameter. Harness quality is directly tied to the agents' reasoning ability, and opus guarantees the highest quality.

**Team reconfiguration:** Only one agent team can be active per session, but you can disband a team and form a new one between Phases. If, like the pipeline pattern, each Phase needs a different combination of experts, save the previous team's outputs to files, tear down the team, and create a new one.

Define each agent in `project/.claude/agents/{name}.md`. Required sections: core role, working principles, input/output protocol, error handling, collaboration. In agent team mode, add a `## Team Communication Protocol` section that specifies the message send/receive targets and the scope of task requests.

> See "Agent definition structure" in `references/agent-design-patterns.md` plus `references/team-examples.md` for the definition template and full actual files.

**Requirements when including a QA agent:**
- The QA agent must use the `general-purpose` type (`Explore` is read-only, so it cannot run verification scripts)
- The essence of QA is not "existence checking" but **"cross-boundary comparison"** — read the API response and the front-end hook at the same time and compare their shapes
- Run QA not once after everything is complete, but **incrementally, right after each module is finished** (incremental QA)
- Detailed guide: see `references/qa-agent-guide.md`

### Phase 4: Skill Generation

Generate the skill each agent will use in `project/.claude/skills/{name}/SKILL.md`. See `references/skill-writing-guide.md` for the detailed authoring guide.

#### 4-0. Existing Skill Overlap Review

Before creating a new skill, check for overlap with the existing skills in `project/.claude/skills/`. When a harness is built repeatedly, skills with overlapping functionality tend to accumulate under different names.

> See "Skill reuse design" in `references/skill-writing-guide.md` for the overlap classification criteria and generalization patterns.

#### 4-1. Skill Structure

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown body
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for repetitive/deterministic tasks
    ├── references/ - Reference docs loaded conditionally
    └── assets/     - Files used in output (templates, images, etc.)
```

#### 4-2. Writing the Description — Drive Triggering Aggressively

The description is the skill's only trigger mechanism. Claude tends to judge triggering conservatively, so write the description **aggressively ("pushy")**.

**Bad example:** `"A skill that processes PDF documents"`
**Good example:** `"Performs every PDF operation — reading PDF files, extracting text/tables, merging, splitting, rotating, watermarking, encryption, OCR, and more. Whenever a .pdf file is mentioned or a PDF output is requested, this skill must be used."`

Key: describe both what the skill does and the concrete trigger situations, and write it so it is distinguished from similar cases that should NOT trigger.

#### 4-3. Body Writing Principles

| Principle | Explanation |
|------|------|
| **Explain the Why** | Instead of forceful directives like "ALWAYS/NEVER," convey why it should be done. When the LLM understands the reason, it judges correctly even in edge cases. |
| **Keep it Lean** | The context window is a shared resource. Aim to keep the SKILL.md body under 500 lines; delete content that does not earn its weight or move it to references/. |
| **Generalize** | Rather than narrow rules that fit only a specific example, explain the principle so it handles varied inputs. No overfitting. |
| **Bundle repeated code** | When a script that agents commonly write during test runs is found, bundle it into `scripts/` ahead of time. |
| **Write imperatively** | Use an imperative/directive tone ("do X", "write Y"). |

#### 4-4. Progressive Disclosure

A skill manages context with a three-stage loading system:

| Stage | Load timing | Size target |
|------|----------|----------|
| **Metadata** (name + description) | Always present in context | ~100 words |
| **SKILL.md body** | When the skill triggers | <500 lines |
| **references/** | Only when needed | Unlimited (scripts can run without loading) |

**Size management rules:**
- When SKILL.md approaches 500 lines, split the details into references/ and leave a pointer in the body saying "when to read this file"
- Reference files of 300+ lines should include a **table of contents (ToC)** at the top
- If there are domain/framework-specific variations, separate them by domain under references/ so only the relevant file is loaded

```
cloud-deploy/
├── SKILL.md (workflow + selection guide)
└── references/
    ├── aws.md    ← loaded only when AWS is selected
    ├── gcp.md
    └── azure.md
```

#### 4-5. Skill–Agent Linking Principles

- 1 agent ↔ 1 to N skills (1:1 or 1:many)
- A skill shared by multiple agents is also possible
- The skill holds "how it is done," and the agent holds "who does it"

> See `references/skill-writing-guide.md` for detailed authoring patterns, examples, and data schema standards.

### Phase 5: Integration & Orchestration

The orchestrator is a special form of skill that weaves individual agents and skills into a single workflow and coordinates the whole team. If the individual skills generated in Phase 4 define "what each agent does and how," the orchestrator defines "who collaborates when and in what order." See `references/orchestrator-template.md` for a concrete template.

**Modifying the orchestrator when extending:** When it is an extension of an existing harness rather than a new build, do not create a new orchestrator — modify the existing one. When adding an agent, reflect the new agent in the team composition, task assignment, and data flow, and add trigger keywords related to the new agent to the description.

The orchestrator pattern depends on the execution mode chosen in Phase 2-1:

#### 5-0. Orchestrator Patterns (by mode)

**Agent team pattern (default):**
The orchestrator forms a team with `TeamCreate` and assigns work with `TaskCreate`. Team members communicate directly via `SendMessage` and self-coordinate. The leader (orchestrator) monitors progress and synthesizes the results.

```
[Orchestrator/Leader]
    ├── TeamCreate(team_name, members)
    ├── TaskCreate(tasks with dependencies)
    ├── Team members self-coordinate (SendMessage)
    ├── Collect and synthesize results
    └── Tear down team
```

**Sub-agent pattern (alternative):**
The orchestrator calls sub-agents directly with the `Agent` tool. Parallel execution uses `run_in_background: true`, and results are returned only to main. Use it when team communication is unnecessary and you want to reduce overhead.

```
[Orchestrator]
    ├── Agent(agent-1, run_in_background=true)
    ├── Agent(agent-2, run_in_background=true)
    ├── Wait for and collect results
    └── Produce integrated output
```

**Hybrid pattern:**
Mix different modes per Phase. Common combinations:
- **Parallel collection (sub) → consensus integration (team)**: In Phase 2, collect independent material in parallel with sub-agents → in Phase 3, form a team for discussion and consensus-based integration
- **Team creation (team) → verification (sub)**: In Phase 2, the team produces a draft → in Phase 3, a single sub-agent independently verifies it
- **Team reconfiguration between Phases**: `TeamDelete` then a new `TeamCreate` per Phase, with sub-agent calls inserted in between

When choosing a hybrid, specify that Phase's execution mode at the top of each Phase section in the orchestrator (e.g., `**Execution mode:** agent team`).

#### 5-1. Data Handoff Protocol

Specify within the orchestrator how data is handed off between agents:

| Strategy | Method | Applicable mode | Suitable when |
|------|------|----------|-----------|
| **Message-based** | Direct communication between members via `SendMessage` | Team | Real-time coordination, feedback exchange, lightweight state handoff |
| **Task-based** | Share work state via `TaskCreate`/`TaskUpdate` | Team | Progress tracking, dependency management, requesting the work itself |
| **File-based** | Write and read files at an agreed path | Team + Sub | Large data, structured outputs, audit trail needed |
| **Return-value-based** | The Agent tool's return message | Sub | Main collects sub-agent results directly |

**Recommended combination (team mode):** task-based (coordination) + file-based (outputs) + message-based (real-time communication)
**Recommended combination (sub mode):** return-value-based (result collection) + file-based (large outputs)
**Hybrid:** apply the matching combination per Phase's execution mode

Rules for file-based handoff:
- Create a `_workspace/` folder under the working directory to store intermediate outputs
- Filename convention: `{phase}_{agent}_{artifact}.{ext}` (e.g., `01_analyst_requirements.md`)
- Output only the final artifact to the user-specified path; preserve intermediate files (`_workspace/`) for post-hoc verification and audit trail

#### 5-2. Error Handling

Include an error-handling policy within the orchestrator. Core principles: retry once, then proceed without that result on repeated failure (note the omission in the report); do not delete conflicting data — annotate it with its source.

> See "Error handling" in `references/orchestrator-template.md` for the per-error-type strategy table and implementation details.

#### 5-3. Team Size Guidelines

| Work scale | Recommended members | Tasks per member |
|----------|------------|--------------|
| Small (5–10 tasks) | 2–3 | 3–5 |
| Medium (10–20 tasks) | 3–5 | 4–6 |
| Large (20+ tasks) | 5–7 | 4–5 |

> The more members, the greater the coordination overhead. Three focused members beat five scattered ones.

#### 5-4. Registering the Harness Pointer in CLAUDE.md

After the harness is configured, register a minimal pointer in the project's `CLAUDE.md`. Since CLAUDE.md is loaded every new session, recording only the harness's existence and trigger rules lets the orchestrator skill handle the rest.

**CLAUDE.md template:**

````markdown
## Harness: {domain name}

**Goal:** {one line on the harness's core goal}

**Trigger:** For work requests related to {domain}, use the `{orchestrator-skill-name}` skill. Simple questions can be answered directly.

**Change Log:**
| Date | Change | Target | Reason |
|------|----------|------|------|
| {YYYY-MM-DD} | Initial configuration | All | - |
````

**What NOT to put in CLAUDE.md:** the agent list, the skill list, the directory structure, and detailed execution rules. Reason: the agent/skill lists are managed by the orchestrator skill and in `.claude/agents/` and `.claude/skills/`, so it is duplication. The directory structure can be checked directly from the file system. CLAUDE.md holds only the **pointer (trigger rules) + change log**.

#### 5-5. Follow-up Support

The orchestrator must handle not only the initial run but also follow-up work. Guarantee these three:

**1. Include follow-up keywords in the orchestrator description:**
The initial-generation keywords alone will not trigger follow-up requests. Follow-up expressions that must be included in the description:
- "run again", "re-run", "update", "modify", "supplement"
- "just redo the {sub-task} of {domain}"
- "based on the previous result", "improve the result"

**2. Add a context-check step to the orchestrator's Phase 1:**
At the start of the workflow, check whether existing outputs exist to decide the execution mode:
- `_workspace/` exists + user requests a partial modification → **partial re-run** (re-invoke only the relevant agent)
- `_workspace/` exists + user provides new input → **new run** (move the existing _workspace to `_workspace_prev/`)
- `_workspace/` does not exist → **initial run**

**3. Include re-invocation guidance in the agent definitions:**
In each agent `.md` file, specify "behavior when a previous output exists":
- If a previous result file exists, read it and incorporate improvements
- If user feedback is given, modify only the relevant part

> See the "Phase 0: Context Check" section of the orchestrator template: `references/orchestrator-template.md`

### Phase 6: Validation & Testing

Validate the generated harness. See `references/skill-testing-guide.md` for the detailed test methodology.

#### 6-1. Structure Validation

- Confirm every agent file is in the correct location
- Validate the skills' frontmatter (name, description)
- Confirm reference consistency between agents
- Confirm no commands were generated

#### 6-2. Validation by Execution Mode

- **Agent team**: Confirm the communication paths between members, task dependencies, and appropriateness of team size
- **Sub-agent**: Confirm each agent's input/output wiring, the `run_in_background` setting, and the return-value collection logic
- **Hybrid**: Confirm each Phase's execution mode is specified in the orchestrator and that data handoff is not broken at Phase boundaries (when transitioning team → sub, that the team's output connects to the sub's input)

#### 6-3. Skill Execution Testing

Perform an actual execution test for each generated skill:

1. **Write test prompts** — write 2–3 realistic test prompts per skill. Write them as concrete, natural sentences a real user might type.

2. **Run a With-skill vs Without-skill comparison** — if possible, run with-skill and without-skill in parallel to confirm the skill's added value. Spawn two agents each:
   - **With-skill**: reads the skill and does the work
   - **Without-skill (baseline)**: does the same prompt without the skill

3. **Evaluate results** — evaluate output quality both qualitatively (user review) and quantitatively (assertion-based). Where the output is objectively verifiable (file creation, data extraction, etc.), define assertions; where it is subjective (writing style, design), rely on user feedback.

4. **Iterative improvement loop** — when the test results reveal problems:
   - **Generalize** the feedback and fix the skill (no narrow fixes that fit only a specific example)
   - Re-test after the fix
   - Repeat until the user is satisfied or there is no more meaningful improvement

5. **Bundle repeated patterns** — when code that agents commonly write during test runs is found (e.g., every test generates the same helper script), bundle that code into `scripts/` ahead of time.

#### 6-4. Trigger Validation

Validate that each skill's description triggers correctly:

1. **Should-trigger queries** (8–10) — varied expressions that should trigger the skill (formal/casual, explicit/implicit)
2. **Should-NOT-trigger queries** (8–10) — "near-miss" queries where the keywords are similar but a different tool/skill is the right fit

**Key to writing near-misses:** a clearly unrelated query like "write a Fibonacci function" has no test value. A **borderline query** — like "extract the chart from this Excel file as a PNG" (xlsx skill vs. image conversion) — makes a good test case.

Also check for trigger conflicts with existing skills at this step.

#### 6-5. Dry-run Testing

- Review whether the orchestrator skill's Phase order is logical
- Confirm there are no empty segments (dead links) in the data handoff path
- Confirm every agent's input matches the previous Phase's output
- Confirm the fallback path per error scenario is executable

#### 6-6. Writing Test Scenarios

- Add a `## Test Scenarios` section to the orchestrator skill
- Describe at least one normal flow + one error flow

### Phase 7: Harness Evolution

A harness is not a static artifact you make once and are done with. It is a system that keeps evolving with user feedback.

#### 7-1. Collecting Feedback After a Run

After every harness run completes, ask the user for feedback:
- "Is there anything you'd like to improve in the result?"
- "Is there anything you'd like to change in the agent team composition or workflow?"

If there is no feedback, move on. Do not force it, but always provide the opportunity.

#### 7-2. Feedback Routing

The modification target differs by feedback type:

| Feedback type | Modification target | Example |
|-----------|----------|------|
| Output quality | The skill of the relevant agent | "The analysis is too shallow" → add depth criteria to the skill |
| Agent role | Agent definition `.md` | "We also need a security review" → add a new agent |
| Workflow order | Orchestrator skill | "Verification should come first" → change the Phase order |
| Team composition | Orchestrator + agents | "These two could be merged" → merge the agents |
| Missing trigger | Skill description | "It doesn't work when phrased this way" → expand the description |

#### 7-3. Change Log

Record every change in the **Change Log** table in CLAUDE.md (the same table as the "Change Log" section of the Phase 5-4 template):

```markdown
**Change Log:**
| Date | Change | Target | Reason |
|------|----------|------|------|
| 2026-04-05 | Initial configuration | All | - |
| 2026-04-07 | Added QA agent | agents/qa.md | Feedback that output quality verification was lacking |
| 2026-04-10 | Added tone guide | skills/content-creator | "Too stiff" feedback |
```

This log tracks how the harness has evolved and prevents regression.

#### 7-4. Evolution Triggers

Propose evolution not only when the user explicitly says "modify the harness," but also in these situations:
- When the same type of feedback recurs two or more times
- When a pattern of an agent repeatedly failing is found
- When the user is observed bypassing the orchestrator to work manually

#### 7-5. Operations/Maintenance Workflow

Systematically perform the check, fix, and sync of an existing harness. Follow this workflow when Phase 0 branched into "operations/maintenance."

**Step 1: Status Audit**
- Compare the `.claude/agents/` file list against the orchestrator skill's agent composition → produce a mismatch list
- Compare the `.claude/skills/` directory list against the orchestrator skill's skill composition → produce a mismatch list
- Report the audit results to the user

**Step 2: Incremental Add/Modify**
- Per the user request, add/modify/delete agents and add/modify/delete skills
- Change one at a time; run Step 3 (sync) immediately after each change

**Step 3: Update the CLAUDE.md Change Log**
- Record the date, change, target, and reason in the change log table

**Step 4: Validate Changes**
- Structure-validate the modified agents/skills (per the Phase 6-1 criteria)
- If the scope of the change affects triggering, do trigger validation (per the Phase 6-4 criteria)
- For large-scale changes (architecture change, adding/deleting 3+ agents), also perform Phase 6-3 (execution testing) and 6-5 (dry-run)
- Do a final check that CLAUDE.md matches the actual files

## Deliverable Checklist

Confirm after generation completes:

- [ ] `project/.claude/agents/` — **agent definition files created (required)** (required even for built-in types)
- [ ] `project/.claude/skills/` — skill files (SKILL.md + references/)
- [ ] 1 orchestrator skill (including data flow + error handling + test scenarios)
- [ ] Execution mode specified (agent team / sub-agent / hybrid; for hybrid, record the mode per Phase)
- [ ] `model: "opus"` parameter specified on every Agent call
- [ ] Existing agent overlap review completed before creating a new agent (Phase 3-0)
- [ ] Existing skill overlap review completed before creating a new skill (Phase 4-0)
- [ ] `.claude/commands/` — nothing generated
- [ ] No conflicts with existing agents/skills
- [ ] Skill description written aggressively ("pushy") — **follow-up keywords included**
- [ ] SKILL.md body within 500 lines; split into references/ if exceeded
- [ ] Execution verified with 2–3 test prompts
- [ ] Trigger validation (should-trigger + should-NOT-trigger) completed
- [ ] **Harness pointer registered in CLAUDE.md** (trigger rules + change log)
- [ ] **Agent/skill add/delete/modify recorded in the CLAUDE.md change log**
- [ ] **Context-check step in the orchestrator's Phase 1** (distinguishing initial/follow-up/partial re-run)

## References

- Harness patterns: `references/agent-design-patterns.md`
- Existing harness examples (including full actual files): `references/team-examples.md`
- Orchestrator template: `references/orchestrator-template.md`
- **Skill writing guide**: `references/skill-writing-guide.md` — authoring patterns, examples, data schema standards
- **Skill testing guide**: `references/skill-testing-guide.md` — testing/evaluation/iterative-improvement methodology
- **QA agent guide**: `references/qa-agent-guide.md` — reference when including a QA agent in a build harness. Includes integration-integrity verification methodology, boundary bug patterns, and a QA agent definition template. Based on 7 bug cases found in real projects.

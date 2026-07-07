# Orchestrator Skill Template

The orchestrator is the top-level skill that coordinates the entire team. Three templates are provided by execution mode:

- **Template A: Agent Team Mode (default)** — top priority when 2 or more agents collaborate
- **Template B: Sub-agent Mode (alternative)** — when team communication is unnecessary
- **Template C: Hybrid Mode** — mix modes per Phase

---

## Template A: Agent Team Mode (default · top priority)

The **default mode to consider first** when 2 or more agents collaborate. Build a team with `TeamCreate` and coordinate via a shared task list and `SendMessage`.

```markdown
---
name: {domain}-orchestrator
description: "Orchestrator that coordinates the {domain} agent team. {initial-run keyword}. Follow-up: always use this skill for requests to edit {domain} results, partial re-run, update, supplement, re-run, or improve previous results."
---

# {Domain} Orchestrator

Integrated skill that coordinates the {domain} agent team to produce {final artifact}.

## Execution Mode: Agent Team

## Agent Composition

| Teammate | Agent Type | Role | Skill | Output |
|------|-------------|------|------|------|
| {teammate-1} | {custom or built-in} | {role} | {skill} | {output-file} |
| {teammate-2} | {custom or built-in} | {role} | {skill} | {output-file} |
| ... | | | | |

## Workflow

### Phase 0: Context Check (follow-up support)

Check whether existing artifacts exist to determine the execution mode:

1. Check whether the `_workspace/` directory exists
2. Determine execution mode:
   - **`_workspace/` absent** → initial run. Proceed to Phase 1
   - **`_workspace/` present + user requests partial edit** → partial re-run. Re-invoke only the relevant agent, and overwrite only the artifacts targeted for edit
   - **`_workspace/` present + new input provided** → new run. Move the existing `_workspace/` to `_workspace_{YYYYMMDD_HHMMSS}/`, then proceed to Phase 1
3. On partial re-run: include the previous artifact paths in the agent prompt so the agent reads the existing results and incorporates the feedback

### Phase 1: Preparation
1. Analyze user input — {what to identify}
2. Create `_workspace/` in the working directory
   - **Initial run**: create a new `_workspace/`
   - **New run**: move the existing `_workspace/` to `_workspace_{YYYYMMDD_HHMMSS}/`, then recreate a new `_workspace/`
3. Save input data to `_workspace/00_input/`

### Phase 2: Team Composition

1. Create the team:
   ```
   TeamCreate(
     team_name: "{domain}-team",
     members: [
       { name: "{teammate-1}", agent_type: "{type}", model: "opus", prompt: "{role description and task instructions}" },
       { name: "{teammate-2}", agent_type: "{type}", model: "opus", prompt: "{role description and task instructions}" },
       ...
     ]
   )
   ```

2. Register tasks:
   ```
   TaskCreate(tasks: [
     { title: "{task1}", description: "{details}", assignee: "{teammate-1}" },
     { title: "{task2}", description: "{details}", assignee: "{teammate-2}" },
     { title: "{task3}", description: "{details}", depends_on: ["{task1}"] },
     ...
   ])
   ```

   > 5–6 tasks per teammate is appropriate. Declare dependent tasks with `depends_on`.

### Phase 3: {main work — e.g., research/generation/analysis}

**Execution method:** teammates self-coordinate

Teammates claim tasks from the shared task list and perform them independently.
The leader monitors progress and intervenes when necessary.

**Inter-teammate communication rules:**
- {teammate-1} passes {what information} to {teammate-2} via SendMessage
- {teammate-2} saves results to a file on task completion and notifies the leader
- If a teammate needs another teammate's results, request them via SendMessage

**Artifact storage:**

| Teammate | Output path |
|------|----------|
| {teammate-1} | `_workspace/{phase}_{teammate-1}_{artifact}.md` |
| {teammate-2} | `_workspace/{phase}_{teammate-2}_{artifact}.md` |

**Leader monitoring:**
- Receive automatic notification when a teammate becomes idle
- When a specific teammate is stuck, instruct via SendMessage or reassign the task
- Check overall progress with TaskGet

### Phase 4: {follow-up work — e.g., verification/integration}
1. Wait for all teammates to complete their tasks (check status with TaskGet)
2. Collect each teammate's artifacts with Read
3. {integration/verification logic}
4. Produce the final artifact: `{output-path}/{filename}`

### Phase 5: Cleanup
1. Request teammates to shut down (SendMessage)
2. Clean up the team (TeamDelete)
3. Preserve the `_workspace/` directory (do not delete intermediate artifacts — for post-hoc verification and audit trail)
4. Report a result summary to the user

> **When team reconfiguration is needed:** If different Phases require different specialist combinations, clean up the current team with TeamDelete, then build the next Phase's team with a new TeamCreate. The previous team's artifacts are preserved in `_workspace/`, so the new team can access them with Read.

## Data Flow

```
[Leader] → TeamCreate → [teammate-1] ←SendMessage→ [teammate-2]
                          │                           │
                          ↓                           ↓
                    artifact-1.md              artifact-2.md
                          │                           │
                          └───────── Read ────────────┘
                                     ↓
                            [Leader: integration]
                                     ↓
                              Final artifact
```

## Error Handling

| Situation | Strategy |
|------|------|
| One teammate fails/stops | Leader detects → check status via SendMessage → restart or create a replacement teammate |
| Majority of teammates fail | Notify the user and confirm whether to proceed |
| Timeout | Use partial results collected so far, terminate incomplete teammates |
| Data conflict between teammates | Note the source and keep both, do not delete |
| Task status lag | Leader checks with TaskGet, then manually TaskUpdate |

## Test Scenarios

### Normal flow
1. User provides {input}
2. Phase 1 derives {analysis result}
3. Phase 2 composes the team ({N} teammates + {M} tasks)
4. Phase 3 has teammates self-coordinate and perform the work
5. Phase 4 integrates artifacts to produce the final result
6. Phase 5 cleans up the team
7. Expected result: `{output-path}/{filename}` produced

### Error flow
1. {teammate-2} stops due to an error in Phase 3
2. Leader receives the idle notification
3. Check status via SendMessage → attempt restart
4. If restart fails, reassign {teammate-2}'s task to {teammate-1}
5. Proceed to Phase 4 with the remaining results
6. Note in the final report: "part of {teammate-2}'s area not collected"
```

---

## Template B: Sub-agent Mode (alternative)

When team communication overhead is unnecessary. Invoke directly with the `Agent` tool and collect results from the return values.

```markdown
---
name: {domain}-orchestrator
description: "Orchestrator that coordinates the {domain} agents. {initial-run keyword}. Include follow-up keywords."
---

## Execution Mode: Sub-agent

## Agent Composition

| Agent | subagent_type | Role | Skill | Output |
|---------|--------------|------|------|------|
| {agent-1} | {built-in or custom} | {role} | {skill} | {output-file} |
| {agent-2} | ... | ... | ... | ... |

## Workflow

### Phase 0: Context Check
(Same as Template A — branch on whether `_workspace/` exists)

### Phase 1: Preparation
1. Analyze input
2. Create `_workspace/` (on initial run, or on a new run right after moving the existing `_workspace/` to an archive directory)

### Phase 2: Parallel Execution
Invoke N Agent tools concurrently in a single message:

| Agent | Input | Output | model | run_in_background |
|---------|------|------|-------|-------------------|
| {agent-1} | {source} | `_workspace/{phase}_{agent}_{artifact}.md` | opus | true |
| {agent-2} | {source} | `_workspace/{phase}_{agent}_{artifact}.md` | opus | true |

### Phase 3: Integration
1. Collect each agent's return value
2. Collect file-based artifacts with Read
3. Apply integration logic → final artifact

### Phase 4: Cleanup
1. Preserve `_workspace/`
2. Report a result summary

## Error Handling
- One agent fails: retry once. On repeated failure, note the omission and proceed
- Majority fail: notify the user and confirm whether to proceed
- Timeout: use partial results collected so far
```

---

## Template C: Hybrid Mode

Use a different execution mode per Phase. Declare `**Execution mode:** {team | sub}` at the top of each Phase.

```markdown
---
name: {domain}-orchestrator
description: "{domain} orchestrator (hybrid). {keyword}. Include follow-up keywords."
---

## Execution Mode: Hybrid

| Phase | Mode | Reason |
|-------|------|------|
| Phase 2 (parallel collection) | Sub-agent | independent source collection, no team communication needed |
| Phase 3 (consensus integration) | Agent Team | conflicting data needs discussion and consensus |
| Phase 4 (independent verification) | Sub-agent | one QA agent performs objective verification |

## Workflow

### Phase 2: Parallel Source Collection
**Execution mode:** Sub-agent

Invoke N agents in parallel with the Agent tool in a single message (`run_in_background: true`).
Save each result to `_workspace/02_{agent}_raw.md`.

### Phase 3: Consensus-based Integration
**Execution mode:** Agent Team

1. Build the integration team with `TeamCreate` (editor + fact-checker + synthesizer)
2. Distribute tasks with `TaskCreate` — all Read the Phase 2 `_workspace/02_*` files
3. Teammates discuss conflicting data via `SendMessage` and derive a file-based consensus
4. Produce the final integrated version `_workspace/03_integrated.md`
5. Clean up the team with `TeamDelete`

### Phase 4: Independent Verification
**Execution mode:** Sub-agent

A single QA sub-agent takes `_workspace/03_integrated.md` as input and produces a verification report.
```

**Hybrid transition rules:**
- Team → sub: always clean up the team with `TeamDelete` before invoking the Agent tool
- Sub → team: pass the sub-agent's file artifacts to teammates as Read paths
- Team → team: clean up the previous team, then a new `TeamCreate` (only one team can be active per session)

---

## Authoring Principles

1. **State the execution mode first** — declare one of "Agent Team" / "Sub-agent" / "Hybrid" at the top of the orchestrator. If hybrid, a per-Phase mode table is mandatory
2. **For team mode, be specific about TeamCreate/SendMessage/TaskCreate usage** — team composition, task registration, communication rules
3. **For sub mode, fully specify the Agent tool parameters** — name, subagent_type, prompt, run_in_background, model
4. **Use absolute file paths** — no relative paths, clear paths relative to `_workspace/`
5. **Declare inter-Phase dependencies** — which Phase depends on which Phase's results. For hybrid, emphasize the mode transition points especially
6. **Handle errors realistically** — do not assume "everything succeeds"
7. **Test scenarios are mandatory** — at least 1 normal + 1 error

## Follow-up Keywords for the description

An orchestrator description needs more than just initial-run keywords. Always include these follow-up expressions:

- re-run / run again / update / edit / supplement
- "redo only the {part} of {domain}"
- "based on the previous result", "improve the result"
- everyday requests related to the domain (e.g., for a launch-strategy harness: "launch", "promotion", "trending", etc.)

Without follow-up keywords, the harness effectively becomes dead code after the first run.

## Reference: Real Orchestrator

Basic structure of a Fan-out/Fan-in pattern orchestrator:
preparation → Phase 0 (context check) → TeamCreate + TaskCreate → N teammates run in parallel → Read + integration → cleanup.
Refer to the research team example in `references/team-examples.md`.

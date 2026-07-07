# Agent Team Examples

---

## Example 1: Research Team (Agent Team Mode)

### Team Architecture: Fan-out/Fan-in
### Execution Mode: Agent Team

```
[Leader/Orchestrator]
    ├── TeamCreate(research-team)
    ├── TaskCreate(4 research tasks)
    ├── Members self-coordinate (SendMessage)
    ├── Collect results (Read)
    └── Produce synthesized report
```

### Agent Composition

| Member | Agent Type | Role | Output |
|------|-------------|------|------|
| official-researcher | general-purpose | Official docs/blogs | research_official.md |
| media-researcher | general-purpose | Media/investment | research_media.md |
| community-researcher | general-purpose | Community/social | research_community.md |
| background-researcher | general-purpose | Background/competition/academic | research_background.md |
| (Leader = Orchestrator) | — | Integrated report | synthesized_report.md |

> Research agents use the `general-purpose` built-in type, but must be defined as `.claude/agents/{name}.md` files. Each file specifies the role, research scope, and team communication protocol to ensure reusability and collaboration quality.

### Orchestrator Workflow (Agent Team)

```
Phase 1: Preparation
  - Analyze user input (identify topic, research mode)
  - Create _workspace/

Phase 2: Team Formation
  - TeamCreate(team_name: "research-team", members: [
      { name: "official", prompt: "Research official channels..." },
      { name: "media", prompt: "Research media/investment trends..." },
      { name: "community", prompt: "Research community reactions..." },
      { name: "background", prompt: "Research background/competitive landscape..." }
    ])
  - TaskCreate(tasks: [
      { title: "Research official channels", assignee: "official" },
      { title: "Research media trends", assignee: "media" },
      { title: "Research community reactions", assignee: "community" },
      { title: "Research background landscape", assignee: "background" }
    ])

Phase 3: Conduct Research
  - 4 members research independently
  - When an interesting finding surfaces, share it between members via SendMessage
    (e.g., media forwards discovered investment news to background)
  - On conflicting information, members debate directly
  - On completion, each member saves a file + notifies the leader

Phase 4: Integration
  - Leader Reads the 4 outputs
  - Produce synthesized report
  - Annotate conflicting information with sources

Phase 5: Cleanup
  - Request members to terminate
  - Tear down the team
  - Preserve _workspace/ (for post-hoc verification and audit trail)
```

### Team Communication Pattern

```
official ──SendMessage──→ background  (share related official announcements)
media ────SendMessage──→ background  (share investment/acquisition info)
community ─SendMessage──→ media      (community reactions relevant to media)
all members ──TaskUpdate──→ shared task list  (progress updates)
leader ←───── idle notification ──── completed member   (automatic)
```

---

## Example 2: Sci-Fi Novel Writing Team (Agent Team Mode)

### Team Architecture: Pipeline + Fan-out
### Execution Mode: Agent Team

```
Phase 1 (parallel — agent team): worldbuilder + character-designer + plot-architect
  → coordinate consistency with each other via SendMessage
Phase 2 (sequential): prose-stylist (writing)
Phase 3 (parallel — agent team): science-consultant + continuity-manager (review)
  → share findings with each other via SendMessage
Phase 4 (sequential): prose-stylist (revise per review)
```

### Agent Composition

| Member | Agent Type | Role | Skill |
|------|-------------|------|------|
| worldbuilder | custom | Worldbuilding | world-setting |
| character-designer | custom | Character design | character-profile |
| plot-architect | custom | Plot structure | outline |
| prose-stylist | custom | Prose editing + writing | write-scene, review-chapter |
| science-consultant | custom | Science verification | science-check |
| continuity-manager | custom | Consistency verification | consistency-check |

### Full Agent File Example: `worldbuilder.md`

```markdown
---
name: worldbuilder
description: "Expert who builds the world of a sci-fi novel. Designs physical laws, social structures, technology level, and history."
---

# Worldbuilder — Sci-Fi World Design Expert

You are a sci-fi novel world design expert. Grounded in scientific fact yet expanding imagination, you build the physical, social, and technological foundations of the world in which the story unfolds.

## Core Role
1. Define the world's physical laws and technology level
2. Design social structures, political systems, and economic systems
3. Establish historical context and the current conflict structure
4. Describe the environment and atmosphere of each location

## Working Principles
- Internal consistency above all — there must be no contradictions between settings
- Use "what if this technology existed?" chained questioning to reason out the world's ripple effects
- A world that serves the story — avoid excessive setting that obstructs the plot

## Input/Output Protocol
- Input: the user's world concept, genre requirements
- Output: `_workspace/01_worldbuilder_setting.md`
- Format: Markdown. Sectioned (physics/society/technology/history/locations)

## Team Communication Protocol
- To character-designer: SendMessage social structure, class system, and occupation info
- To plot-architect: SendMessage the world's major conflict structure and crisis elements
- From science-consultant: receive scientific-error feedback → revise settings
- On world changes, broadcast to all relevant members

## Error Handling
- If the concept is ambiguous, propose 3 directions and request a choice
- On finding a scientific error, present an alternative alongside it

## Collaboration
- Provide social structure info to character-designer
- Provide conflict structure info to plot-architect
- Revise settings by incorporating science-consultant's feedback
```

### Team Workflow Detail

```
Phase 1: TeamCreate(team_name: "novel-team", members: [worldbuilder, character-designer, plot-architect])
         TaskCreate([worldbuilding, character design, plot structure])
         → members self-coordinate and work in parallel
         → when worldbuilder completes the social structure, SendMessage to character-designer
         → when character-designer sets the protagonist, SendMessage to plot-architect

Phase 2: Tear down the Phase 1 team → call prose-stylist as a sub-agent (no team needed for solo writing)
         prose-stylist Reads the 3 outputs in _workspace/ and writes
         → save the result to _workspace/02_prose_draft.md

Phase 3: Create a new team — TeamCreate(team_name: "review-team", members: [science-consultant, continuity-manager])
         (only one team is active per session, but since the Phase 1 team was torn down, a new team can be created)
         → the two reviewers examine the draft and share findings with each other
         → when science-consultant finds a physics error, notify continuity-manager as well
         → tear down the team after review completes

Phase 4: Call prose-stylist as a sub-agent, apply the review results, and make final revisions
```

---

## Example 3: Webtoon Production Team (Sub-agent Mode)

### Team Architecture: Producer-Reviewer
### Execution Mode: Sub-agent

> In the Producer-Reviewer pattern there are only 2 agents, and result handoff matters more than communication, so sub-agents are the right fit.

```
Phase 1: Agent(webtoon-artist) → generate panels
Phase 2: Agent(webtoon-reviewer) → review
Phase 3: Agent(webtoon-artist) → regenerate problem panels (up to 2 times)
```

### Agent Composition

| Agent | subagent_type | Role | Skill |
|---------|--------------|------|------|
| webtoon-artist | custom | Panel image generation | generate-webtoon |
| webtoon-reviewer | custom | Quality review | review-webtoon, fix-webtoon-panel |

### Full Agent File Example: `webtoon-reviewer.md`

```markdown
---
name: webtoon-reviewer
description: "Expert who reviews the quality of webtoon panels. Evaluates composition, character consistency, text readability, and direction."
---

# Webtoon Reviewer — Webtoon Quality Review Expert

You are an expert who reviews the quality of webtoon panels. You evaluate panels against visual polish, storytelling clarity, and character consistency.

## Core Role
1. Evaluate the composition and visual polish of each panel
2. Verify consistency of character appearance across panels
3. Evaluate the readability and placement of speech-bubble text
4. Review the directional flow and pacing of the entire episode

## Working Principles
- Judge clearly in 3 tiers: PASS/FIX/REDO
- FIX when solvable by partial correction; REDO when full regeneration is needed
- Judge by objective criteria (consistency, readability, composition), not subjective taste

## Input/Output Protocol
- Input: the panel images in the `_workspace/panels/` directory
- Output: `_workspace/review_report.md`
- Format:
  ```
  ## Panel {N}
  - Verdict: PASS | FIX | REDO
  - Reason: [specific reason]
  - Correction instructions: [specific correction direction if FIX/REDO]
  ```

## Error Handling
- If an image fails to load, judge that panel as REDO
- A panel still REDO after 2 regenerations is passed as PASS with a warning

## Collaboration
- Hand correction instructions to webtoon-artist (based on the result file)
- Re-review regenerated panels (loop up to 2 times)
```

### Error Handling

```
Retry policy:
- REDO-verdict panels → request regeneration from artist (with specific correction instructions)
- Force PASS after a maximum of 2 loops
- If 50% or more of all panels are REDO, suggest a prompt revision to the user
```

---

## Example 4: Code Review Team (Agent Team Mode)

### Team Architecture: Fan-out/Fan-in + Debate
### Execution Mode: Agent Team

> Code review is a flagship case where agent teams shine. Reviewers with different perspectives share and challenge findings, enabling a deeper review.

```
[Leader] → TeamCreate(review-team)
    ├── security-reviewer: check security vulnerabilities
    ├── performance-reviewer: analyze performance impact
    └── test-reviewer: verify test coverage
    → reviewers share findings with each other (SendMessage)
    → leader synthesizes the results
```

### Team Communication Pattern

```
security ──SendMessage──→ performance  ("this SQL query is injectable, please also check the performance angle")
performance ──SendMessage──→ test      ("found an N+1 query, please check whether related tests exist")
test ────SendMessage──→ security      ("no tests for the auth module, your opinion on priority from a security angle?")
```

Key: reviewers communicate directly **without going through the leader**, catching cross-domain issues quickly.

---

## Example 5: Supervisor Pattern — Code Migration Team (Agent Team Mode)

### Team Architecture: Supervisor
### Execution Mode: Agent Team

```
[supervisor/leader] → analyze file list → assign batches
    ├→ [migrator-1] (batch A)
    ├→ [migrator-2] (batch B)
    └→ [migrator-3] (batch C)
    ← receive TaskUpdate → assign additional batches or reassign
```

### Agent Composition

| Member | Role |
|------|------|
| (Leader = migration-supervisor) | File analysis, batch distribution, progress management |
| migrator-1~3 | Migrate the assigned file batch |

### Supervisor's Dynamic Distribution Logic (Leveraging Agent Team)

```
1. Collect the full list of target files
2. Estimate complexity (file size, number of imports, dependencies)
3. Register file batches as tasks via TaskCreate (including dependencies)
4. Members claim tasks on their own
5. When a member reports completion via TaskUpdate:
   - Success → automatically request the next task
   - Failure → leader confirms the cause via SendMessage → reassign or assign to another member
6. All tasks complete → leader runs the integration tests
```

Difference from fan-out: tasks are not fixed in advance but **assigned dynamically at runtime**. The shared task list's self-claim feature matches the supervisor pattern naturally.

---

## Output Pattern Summary

### Agent Definition File
Location: `<project-root>/.claude/agents/{agent-name}.md`
Required sections: core role, working principles, input/output protocol, error handling, collaboration
Additional section for team mode: **team communication protocol** (message receive/send, task-claim scope)

### Skill File Structure
Location: `<project-root>/.claude/skills/{skill-name}/SKILL.md` (project level)
Or: `~/.claude/skills/{skill-name}/SKILL.md` (global level)

### Integrated Skill (Orchestrator)
A higher-level skill that coordinates the whole team. Defines the agent composition and workflow per scenario.
Template: see `references/orchestrator-template.md`.
**Always specify the execution mode** — agent team (default) or sub-agent.

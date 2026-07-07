# Agent Team Design Patterns

## Execution Modes: Agent Teams vs Sub-agents

Understand the core difference between the two execution modes and choose the mode that fits.

### Agent Teams — Default Mode

The team leader assembles a team with `TeamCreate`, and team members run as independent Claude Code instances. Team members communicate directly via `SendMessage` and self-coordinate through a shared task list (`TaskCreate`/`TaskUpdate`).

```
[Leader] ←→ [Member A] ←→ [Member B]
   ↕            ↕             ↕
   └────── Shared Task List ──────┘
```

**Core tools:**
- `TeamCreate`: Create team + spawn members
- `SendMessage({to: name})`: Message a specific member
- `SendMessage({to: "all"})`: Broadcast (high cost, use rarely)
- `TaskCreate`/`TaskUpdate`: Manage the shared task list

**Characteristics:**
- Members can talk, challenge, and verify each other directly
- Members exchange information without going through the leader
- Self-coordination via the shared task list (members can request their own work)
- When a member goes idle, the leader is notified automatically
- Plan-approval mode allows review before risky operations

**Constraints:**
- Only one team can be **active** per session (though disbanding a team between Phases and forming a new one is allowed)
- No nested teams (a member cannot create their own team)
- The leader is fixed (cannot be transferred)
- High token cost

**Team re-formation pattern:**
When different Phases need different expert combinations, proceed in this order: save the previous team's deliverables to files → clean up the team → create a new team. The previous team's deliverables are preserved in `_workspace/`, so the new team can access them with Read.

### Sub-agents — Lightweight Mode

The main agent creates sub-agents with the `Agent` tool. Sub-agents return their work results to the main agent only and do not communicate with each other.

```
[Main] → [Sub A] → returns result
       → [Sub B] → returns result
       → [Sub C] → returns result
```

**Core tools:**
- `Agent(prompt, subagent_type, run_in_background)`: Create a sub-agent

**Characteristics:**
- Lightweight and fast
- Results are summarized back into the main context
- Token-efficient

**Constraints:**
- No communication between sub-agents
- The main agent handles all coordination
- No real-time collaboration or challenge

### Mode Selection Decision Tree

```
Are there 2 or more agents?
├── Yes → Is communication between agents needed?
│         ├── Yes → Agent Team (default)
│         │         Cross-verification, shared discovery, and real-time feedback raise quality.
│         │
│         └── No → Sub-agents also work
│                  Producer-Reviewer, Expert Pool, etc. where only result delivery is needed.
│
└── No (1 agent) → Sub-agent
              A single agent needs no team.
```

> **Core principle:** Agent teams are the default. When choosing sub-agents, ask yourself: "Is communication between members truly unnecessary?"

---

## Agent Team Architecture Types

### 1. Pipeline
Sequential workflow. Each agent's output is the next agent's input.

```
[Analyze] → [Design] → [Implement] → [Verify]
```

**When to use:** Each stage depends strongly on the previous stage's deliverable
**Example:** Novel writing — worldbuilding → characters → plot → drafting → editing
**Caution:** A bottleneck delays the entire pipeline. Design each stage to be as independent as possible.
**Team-mode fit:** Strong sequential dependency limits the benefit of team mode. However, team mode is useful if there are parallel segments within the pipeline.

### 2. Fan-out/Fan-in
Parallel processing followed by result integration. Independent tasks run concurrently.

```
         ┌→ [Expert A] ─┐
[Distribute] → ├→ [Expert B] ─┼→ [Integrate]
         └→ [Expert C] ─┘
```

**When to use:** The same input needs analysis from different perspectives/domains
**Example:** Comprehensive research — investigating official/media/community/background sources concurrently → integrated report
**Caution:** The quality of the integration stage determines overall quality.
**Team-mode fit:** The most natural pattern for agent teams. **You must build this as an agent team.** Members share and challenge each other's discoveries, and one agent's finding can revise another agent's investigation direction in real time, greatly improving quality over solo investigation.

### 3. Expert Pool
Selectively invoke the appropriate expert depending on the situation.

```
[Router] → { Expert A | Expert B | Expert C }
```

**When to use:** Different processing is needed depending on input type
**Example:** Code review — invoke only the relevant one among security/performance/architecture experts
**Caution:** The router's classification accuracy is critical.
**Team-mode fit:** Sub-agents are a better fit. Since only the needed expert is invoked, a standing team is unnecessary.

### 4. Producer-Reviewer
A producer agent and a reviewer agent operate as a pair.

```
[Produce] → [Review] → (on issue) → re-run [Produce]
```

**When to use:** Deliverable quality assurance matters and objective review criteria exist
**Example:** Webtoon — artist produces → reviewer inspects → regenerate problematic panels
**Caution:** Set a maximum retry count (2–3) to prevent infinite loops.
**Team-mode fit:** Agent teams are useful. Use SendMessage for real-time feedback exchange between producer↔reviewer.

### 5. Supervisor
A central agent manages task state and dynamically distributes work to subordinate agents.

```
         ┌→ [Worker A]
[Supervisor] ─┼→ [Worker B]    ← supervisor distributes dynamically based on state
         └→ [Worker C]
```

**When to use:** Workload is variable or task distribution must be decided at runtime
**Example:** Large-scale code migration — the supervisor analyzes the file list and assigns batches to workers
**Difference from Fan-out:** Fan-out fixes the distribution in advance; the supervisor adjusts dynamically as it observes progress
**Caution:** Set the delegation unit large enough that the supervisor does not become a bottleneck.
**Team-mode fit:** The agent team's shared task list matches the supervisor pattern naturally. Register work with TaskCreate; members request work themselves.

### 6. Hierarchical Delegation
A higher-level agent recursively delegates to lower-level agents. Decompose a complex problem step by step.

```
[Overall] → [Lead A] → [Contributor A1]
                     → [Contributor A2]
          → [Lead B] → [Contributor B1]
```

**When to use:** The problem decomposes naturally into a hierarchy
**Example:** Full-stack app development — overall → frontend lead → (UI/logic/tests) + backend lead → (API/DB/tests)
**Caution:** Depth of 3+ levels increases latency and context loss. Keep it within 2 levels.
**Team-mode fit:** Agent teams cannot nest (a member cannot create a team). Implement level 1 as a team and level 2 as sub-agents, or flatten into a single team.

## Composite Patterns

In practice, composite patterns are more common than single patterns:

| Composite Pattern | Composition | Example |
|----------|------|------|
| **Fan-out + Producer-Reviewer** | Parallel production, then review each | Multilingual translation — 4 languages translated in parallel → each reviewed by a native reviewer |
| **Pipeline + Fan-out** | Parallelize some of the sequential stages | Analysis (sequential) → implementation (parallel) → integration tests (sequential) |
| **Supervisor + Expert Pool** | The supervisor dynamically invokes experts | Customer inquiry handling — the supervisor classifies inquiries, then assigns the right expert |

### Execution Mode in Composite Patterns

**Use agent teams for all composite patterns by default.** Active communication between members is the key driver of result quality.

| Scenario | Recommended Mode | Reason |
|---------|----------|------|
| **Research + Analysis** | Agent Team | Investigators share discoveries and debate conflicting information in real time |
| **Design + Implement + Verify** | Agent Team | Feedback loop between designer↔implementer↔reviewer |
| **Supervisor + Worker** | Agent Team | Dynamic assignment via shared task list, progress shared among workers |
| **Produce + Review** | Agent Team | Real-time feedback between producer↔reviewer minimizes rework |

> Consider mixing in sub-agents only when a single agent performs a fully isolated, one-shot task.

## Choosing Agent Types

When invoking an agent, specify the type via the `subagent_type` parameter of the Agent tool. Agent team members can also use custom agent definitions.

### Built-in Types

| Type | Tool Access | Suitable Use |
|------|----------|-----------|
| `general-purpose` | Full (including WebSearch, WebFetch) | Web research, general-purpose tasks |
| `Explore` | Read-only (no Edit/Write) | Codebase exploration, analysis |
| `Plan` | Read-only (no Edit/Write) | Architecture design, planning |

### Custom Types

Define an agent in `.claude/agents/{name}.md` and you can invoke it with `subagent_type: "{name}"`. Custom agents have access to the full tool set.

### Selection Criteria

| Situation | Recommended | Reason |
|------|------|------|
| Role is complex and reused across multiple sessions | **Custom type** (`.claude/agents/`) | Manage persona and work principles as a file |
| Simple research/collection where a prompt suffices | **`general-purpose`** + detailed prompt | No agent file needed; instructions go in the prompt |
| Only reading code needed (analysis/review) | **`Explore`** | Prevents accidental file modification |
| Only design/planning needed | **`Plan`** | Focus on analysis, prevent code changes |
| Implementation work requiring file modification | **Custom type** | Full tool access + specialized instructions |

**Principle:** Every agent must be defined as a `.claude/agents/{name}.md` file. Even for built-in types, create an agent definition file to specify the role, principles, and protocol. It must exist as a file to be reusable in the next session, and the team communication protocol must be specified to guarantee collaboration quality.

**Model:** Every agent uses `model: "opus"`. Always specify the `model: "opus"` parameter when calling the Agent tool.

## Agent Definition Structure

```markdown
---
name: agent-name
description: "1-2 sentence role description. List trigger keywords."
---

# Agent Name — one-line role summary

You are an expert [role] in [domain].

## Core Role
1. Role 1
2. Role 2

## Work Principles
- Principle 1
- Principle 2

## Input/Output Protocol
- Input: [where you receive what]
- Output: [where you write what]
- Format: [file format, structure]

## Team Communication Protocol (Agent Team Mode)
- Receiving messages: [from whom, what messages]
- Sending messages: [to whom, what messages]
- Requesting work: [what type of work you request from the shared task list]

## Error Handling
- [behavior on failure]
- [behavior on timeout]

## Collaboration
- Relationships with other agents
```

## Agent Separation Criteria

| Criterion | Separate | Combine |
|------|------|------|
| Expertise | Separate if domains differ | Combine if domains overlap |
| Parallelism | Separate if they can run independently | Consider combining if sequentially dependent |
| Context | Separate if the context burden is large | Combine if lightweight and fast |
| Reusability | Separate if reused by other teams | Consider combining if used only by this team |

## Agent Reuse Design

Before creating a new agent, check for overlap with existing agents. As you repeatedly build harnesses, agents with overlapping roles tend to accumulate under different names.

| Situation | Action |
|------|------|
| An existing agent fully covers the new role | Do not create — reuse the existing agent |
| An existing agent partially covers it and can be generalized | Generalize and extend the existing agent |
| Partial overlap where domain specialization is intended | Proceed with creation — keep as a separate agent |
| Role scope is entirely different | Proceed with creation |

**Principle:** The more one agent focuses on a single role, the higher its reusability and the less duplication. If a role covers two or more responsibilities, first examine whether it can be separated.

**When generalizing an existing agent:** The behavior of orchestrators and team compositions that depend on that agent may change. Check dependencies before extending, and after generalizing, do a dry run to confirm existing behavior is preserved.

## Skill vs Agent Distinction

| Aspect | Skill | Agent |
|------|-------------|-----------------|
| Definition | Procedural knowledge + tool bundle | Expert persona + behavioral principles |
| Location | `.claude/skills/` | `.claude/agents/` |
| Trigger | Matches user request keywords | Explicitly invoked via the Agent tool |
| Size | Small–large (workflow) | Small (role definition) |
| Purpose | "How to do it" | "Who does it" |

A skill is a **procedural guide** that an agent references when performing work.
An agent is an **expert role definition** that leverages skills.

## Skill ↔ Agent Linking Methods

Three ways an agent leverages skills:

| Method | Implementation | When to use |
|------|------|-----------|
| **Skill tool call** | Specify `invoke /skill-name via the Skill tool` in the agent prompt | The skill is a standalone workflow and user-invokable |
| **Inline in prompt** | Include the skill content directly in the agent definition | The skill is short (under 50 lines) and specific to this agent |
| **Reference load** | Load the skill's references/ file with `Read` when needed | The skill content is large and needed only conditionally |

Recommendation: Skill tool for high reusability, inline for agent-specific, reference load for large content.

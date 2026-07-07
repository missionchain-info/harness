# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Duplication review step before creating new agents/skills (Phase 3-0, Phase 4-0)
- `references/agent-design-patterns.md` "Agent reuse design" section
- `references/skill-writing-guide.md` §9 "Skill reuse design"

### Changed
- Explicit 3-0/4-0 entries in the Phase selection matrix
- Added a reuse review step pointer to Phase 2-3
- Added two reuse review items to the deliverables checklist

---

## [1.2.1] - 2026-04-18

### Fixed

- **Version consistency sync** — README.md / README_KO.md / README_JA.md badges showed `v1.0.1`, `.claude-plugin/marketplace.json` showed `1.1.0`, and `.claude-plugin/plugin.json` showed `1.2.0`, a three-way mismatch → unified all to **v1.2.0** (using plugin.json as the source of truth)
- **Preparation to resolve the zero tagged-releases state** — drafted a plan for retroactive v1.0.0 / v1.0.1 / v1.1.0 / v1.2.0 tags (see `_workspace/release/audit-2026-04-18.md` §4)

### Added

- **Positioning statement: "harness factory"** — introduced a self-defining category phrase at the top of the README. Claims the category as "a harness factory that mass-produces agents + skills per domain" (differentiated from single-agent/prompt frameworks)
- **CONTRIBUTING.md** — contribution guide and stated SLA (72h first response on PRs, 48h issue triage). Lowers the community onboarding barrier
- **docs/ directory** — new home for long-form documentation (architecture, migration, pattern catalog). Prevents README bloat and improves searchability
- **Issue #3 response policy** — added an official response template and triage process for community issues

### Changed

- `.claude-plugin/marketplace.json` version: `1.1.0` → `1.2.0`
- README badges (EN/KO/JA, 3 files): `Version-1.0.1` → `Version-1.2.0`
- **Rewrote `.claude-plugin/plugin.json` description** — `"Agent Team & Skill Architect — Meta-skill that designs..."` → `"The team-architecture factory for Claude Code — a meta-skill that turns a domain description into an agent team and the skills they use, with six pre-defined team-architecture patterns..."` (EN+KO side by side, reflecting the L3 Meta-Factory positioning)
- **Expanded `.claude-plugin/plugin.json` keywords** — 5 → 17 (added `harness-factory`, `team-architecture-factory`, `claude-code-plugin`, `agent-scaffolding`, `multi-agent`, plus 6 pattern keywords)

## [1.2.0] - 2026-04-08

### Changed

- **Simplified CLAUDE.md registration policy (duplication removed)** — switched Phase 5-4 from "context registration" to "pointer registration". Removed the detailed agent list, skill list, directory structure, and execution rules from CLAUDE.md, leaving only the **trigger rules + change log**. The agent/skill lists are now managed from a single source in `.claude/agents/`, `.claude/skills/`, and the orchestrator skill
- **Removed the Phase 3/4 interim sync steps** — removed the interim sync instructions in Phase 3/4 to reduce the CLAUDE.md sync burden. The final pointer registration now happens only once, in Phase 5-4
- **Redefined core principle #3** — "register the harness context in CLAUDE.md" → "register the harness pointer in CLAUDE.md"
- **Removed the CLAUDE.md vs orchestrator role-split table** — the table became unnecessary once things were simplified to the pointer policy

### Added

- **Phase 2-1: hybrid execution mode** — added a hybrid pattern that mixes modes per Phase on top of agent team / sub-agent. Documents common combinations (parallel collection → consensus integration, team creation → verification, team reconfiguration between Phases)
- **Phase 2-1 execution mode comparison table** — provides the characteristics of the three modes (team/sub/hybrid) and a 3-step decision order
- **Phase 5-0 hybrid orchestrator pattern** — a rule for stating the execution mode at the top of each Phase when using a hybrid configuration
- **Phase 5-1 return-value-based data passing** — added a data-passing strategy specific to sub-agent mode (existing message/task/file + return value)
- **Phase 5-1 recommended combinations (sub/hybrid)** — documents the recommended data-passing combinations for sub mode and hybrid, beyond team mode

## [1.1.0] - 2026-04-05

### Added

- **Phase 0: Status Audit** — on trigger, first check the existing harness state and route to one of three branches: new build / extend existing / operations·maintenance
- **Existing-extension Phase selection matrix** — a decision table specifying the required Phases per case (add agent / add skill / change architecture)
- **Phase 3/4 CLAUDE.md interim sync** — reflect into CLAUDE.md immediately after creating agents·skills (resilient to session interruption)
- **Phase 5-4: register the harness context in CLAUDE.md** — records the agent team structure, skill list, execution rules, directory structure, and change log. Includes the CLAUDE.md vs orchestrator role-split table
- **Phase 5-5: follow-up support** — the orchestrator description must include follow-up keywords, and the Phase 0 context check step automatically distinguishes initial / partial re-run / new run
- **Phase 5 orchestrator modification path** — a guide for modifying the orchestrator instead of creating a new one when extending an existing harness
- **Phase 7: harness evolution mechanism** — collect feedback after execution → map feedback types to modification targets → record in the change log → automatic evolution trigger
- **Phase 7-5: operations/maintenance workflow** — 4 steps: Status Audit → incremental modification → CLAUDE.md sync → change verification
- **Operations/maintenance triggers in the description** — keywords such as 'harness check', 'harness audit', 'harness status', 'agent/skill sync'
- **Strengthened deliverables checklist** — added items for CLAUDE.md sync completion, change log recording, and Phase 0 context check
- Added Phase 0 (context check) to the orchestrator template — applies to both agent team and sub-agent modes
- Included a follow-up keyword pattern in the orchestrator description template

### Changed

- Expanded core principles from 2 to 4 (added CLAUDE.md registration and the evolution system)
- **Unified "evolution log" → "Change Log"** — standardized the name and schema (4 columns: date/change/target/reason) across all sections
- **Phase 1 Step 3** — changed to analyze conflicts based on the Phase 0 audit results (duplication removed)
- **5-4 CLAUDE.md template code block** — fixed broken nested rendering (3 backticks → 4 backticks)
- **Expanded the role-split table** — added rows for skill list, directory structure, and change log
- **Orchestrator template** — added a Phase 0 context check step and a follow-up keyword guide

## [1.0.1] - 2026-03-28

### Changed

- Removed duplicated content between SKILL.md ↔ references (330 lines → 285 lines)
  - Phase 2-1: execution mode comparison table/bullets → core principles + agent-design-patterns.md pointer
  - Phase 2-3: agent separation criteria bullets → 4-axis summary + agent-design-patterns.md pointer
  - Phase 3: agent definition template code block → list of required sections + references pointer
  - Phase 5-2: 5-row error handling table → core principles + orchestrator-template.md pointer

## [1.0.0] - 2026-03-27

### Added

- Meta-skill for building a harness based on a 6-Phase workflow
- 6 agent architecture patterns (pipeline, fan-out/fan-in, expert pool, generate-verify, supervisor, hierarchical delegation)
- Support for agent team / sub-agent execution modes
- Skill creation guide based on Progressive Disclosure
- Orchestrator templates (agent team mode + sub-agent mode)
- QA agent integration guide (based on 7 real-project bug cases)
- Skill testing/evaluation methodology (With-skill vs Without-skill comparison)
- 5 real-world team composition examples (research, fiction, webtoon, code review, migration)

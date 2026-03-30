# ruflo-swarm

A Claude Cowork skill that orchestrates **50+ specialized AI agents in parallel** on any software project, powered by [Ruflo v3.5](https://github.com/ruvnet/ruflo) enterprise orchestration.

## Trigger
Invoke `/swarm` or `/ruflo` in Claude Cowork to activate.

## What it does
- Detects your project type: **build / audit / refactor / performance / docs**
- Spins up 6 parallel sub-swarms × up to 8 agents = **48–54 agents total**
- Automatically leverages all 100+ skills you have installed (Phase 0.5 Skill Discovery)
- Produces 4 mandatory deliverables every run:
  1. **Working code files**
  2. **Interactive HTML progress dashboard** (`swarm-dashboard.html`)
  3. **Verification report** (`verification-report.md`)
  4. **Project summary** (`project-summary.md`)

## Files
| File | Description |
|------|-------------|
| `SKILL.md` | Full skill definition — phases, router, sub-swarm prompts, verification gates |
| `references/agent-types.md` | Catalog of 60+ Ruflo agent types with 3-tier model routing |
| `references/workflow-templates.md` | Pre-built workflow templates (feature, bugfix, security, refactor, docs) |

## Built on
[Ruflo v3.5](https://github.com/ruvnet/ruflo) — Enterprise AI orchestration platform (259 MCP tools, 60+ agent types, 6000+ commits)

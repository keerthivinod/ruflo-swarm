# Ruflo Agent Types — Full Catalog

These are the agent types available in Ruflo v3.5. Use the `type` field when calling `mcp__ruflo__agent_spawn`.

## Core Development Agents

| Type | Capabilities | Best For |
|------|-------------|---------|
| `coder` | code-generation, refactoring, debugging | General implementation |
| `architect` | system-design, api-design, documentation | Architecture decisions |
| `reviewer` | code-review, quality-analysis, security-review | PR reviews, audits |
| `tester` | test-writing, coverage-analysis, regression | QA and test suites |
| `security-architect` | threat-modeling, vulnerability-scanning, compliance | Security reviews |

## Specialized Agents

| Type | Capabilities | Best For |
|------|-------------|---------|
| `backend-engineer` | api-implementation, database-integration, services | Backend development |
| `frontend-engineer` | ui-components, state-management, accessibility | Frontend development |
| `database-engineer` | schema-design, query-optimization, migrations | Data layer |
| `api-designer` | openapi-spec, contract-design, versioning | API contracts |
| `devops-engineer` | ci-cd, containerization, infrastructure | Deployment pipelines |
| `performance-engineer` | profiling, optimization, load-testing | Performance work |
| `security-auditor` | vulnerability-scanning, penetration-testing, OWASP | Security scanning |
| `tech-writer` | documentation, README, user-guides | Docs |
| `data-scientist` | data-analysis, modeling, visualization | Data projects |
| `ml-engineer` | model-training, inference, pipelines | ML work |

## Coordination Agents

| Type | Capabilities | Best For |
|------|-------------|---------|
| `coordinator` | task-routing, memory-coordination, status-tracking | Sub-swarm leadership |
| `researcher` | web-search, code-analysis, requirement-extraction | Discovery phase |
| `analyst` | requirements-analysis, gap-analysis, risk-assessment | Analysis tasks |
| `memory-specialist` | knowledge-graph, pattern-storage, retrieval | Memory management |

## 3-Tier Model Routing

Ruflo automatically routes to the cheapest capable model:

| Tier | Handler | When |
|------|---------|------|
| 1 | WASM Agent Booster | Simple transforms (<1ms, free) |
| 2 | Haiku | Low-complexity tasks (<30% complexity score) |
| 3 | Sonnet/Opus | Complex reasoning, architecture, security |

Check for `[AGENT_BOOSTER_AVAILABLE]` before spawning — use Edit tool directly for simple transforms.

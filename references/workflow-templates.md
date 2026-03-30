# Ruflo Workflow Templates

Pre-built templates for common project types. Pass the template name to `mcp__ruflo__workflow_template`.

## Feature Development (`feature`)
**Pipeline:** Architect → Coder → Tester → Reviewer
**Sub-swarms:** Architecture (1), Backend (2), Frontend (3), Testing (4)
**Use for:** New features, greenfield modules, API additions

## Bug Fix (`bugfix`)
**Pipeline:** Researcher → Coder → Tester
**Sub-swarms:** Research (1), Implementation (2), Testing (3)
**Use for:** Known bugs, regressions, production issues

## Security Audit (`security`)
**Pipeline:** Analyst → Scanner → Reporter
**Sub-swarms:** Threat Modeling (1), Vulnerability Scan (2), Remediation (3)
**Use for:** Security reviews, CVE scanning, compliance audits

## Refactor (`refactor`)
**Pipeline:** Architect → Refactorer → Tester
**Sub-swarms:** Analysis (1), Refactoring (2), Testing (3)
**Use for:** Code modernization, tech debt reduction, restructuring

## Full-Stack App (`fullstack`)
**Pipeline:** Architecture → Backend → Frontend → Testing → Security → Docs
**Sub-swarms:** All 6 (full 50+ agent deployment)
**Use for:** Complete applications, major new products

## Performance Optimization (`performance`)
**Pipeline:** Profiler → Optimizer → Load-Tester
**Sub-swarms:** Profiling (1), Optimization (2), Benchmarking (3)
**Use for:** Slow systems, scaling issues, latency reduction

## Documentation (`docs`)
**Pipeline:** Researcher → API-Doc-Writer → Tech-Writer
**Sub-swarms:** Research (1), Documentation (2)
**Use for:** README, API docs, user guides

## How to Use

```javascript
// Get a template
mcp__ruflo__workflow_template({ name: "feature" })

// Then execute it
mcp__ruflo__workflow_execute({
  workflow_id: "[id from create]",
  input: { task: "[project description]" }
})
```

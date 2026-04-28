# ld-architecture

Reusable D2 architecture system for LaunchDarkly.

## Structure

- `modules/` → shared LaunchDarkly modules used across diagram families
- `aiconfigs/modules/` → AI Configs-specific runtime modules
- `aiconfigs/diagrams/` → composed AI Configs diagrams

## Generate diagrams

From the repo root:

```bash
d2 aiconfigs/diagrams/code/ai_configs_code_overview.d2 output/aiconfigs_code.svg
d2 aiconfigs/diagrams/agents/ai_configs_agents_overview.d2 output/aiconfigs_agents.svg
```

## Current diagram families

- AI Configs for Code
- AI Configs for Agents

## Intended future expansion

- gateway / orchestrator
- SDK deep dive
- evaluation pipeline
- retrieval / RAG
- guardrails / rollback / remediation

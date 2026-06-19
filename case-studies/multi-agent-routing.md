# Case Study: Multi-Agent Routing

> Public portfolio case study. All names, IDs, domains, tokens, chat identifiers, email addresses, workflow data, logs, and infrastructure details are anonymized or replaced with placeholders.

## Problem

Organize multiple specialized AI-agent roles so that planning, infrastructure operations, companion interactions, and task execution remain understandable and maintainable.

## Architecture

The ecosystem is represented as a set of role-based agents: an orchestrator, planning/writing assistant, operations-focused assistant, and companion bridge. Routing decisions are documented by task type rather than by private prompts or internal state.

## Tools used

- Hermes Agent
- Agent role documentation
- Messaging gateways
- API model providers
- Dockerized runtime patterns
- Markdown architecture maps

## Difficulties encountered

- Preventing role documentation from exposing private prompts.
- Explaining agent boundaries clearly.
- Avoiding unnecessary complexity in the public portfolio.
- Keeping the system credible as a junior/professional portfolio artifact.

## Solution applied

Created `agents/` role descriptions and `architecture/agents-map.md` with sanitized responsibilities, allowed data flows, and examples. Private implementation details are replaced with generic architecture patterns.

## Lessons learned

- Multi-agent systems need clear ownership of tasks.
- A role map is often more useful than a complex diagram.
- Portfolio documentation should explain why the system is designed that way, not just list tools.

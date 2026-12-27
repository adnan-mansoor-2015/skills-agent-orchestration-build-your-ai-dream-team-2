# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard project.

## Orchestrator

- **Model:** Runtime-selected; not pinned
- **Responsibility:** Coordinates the Planner, Coder, and Designer, turns their plans into phases, delegates work with clear file boundaries, and verifies the integrated result.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Model:** Runtime-selected; not pinned
- **Responsibility:** Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical implementation plan for the Orchestrator.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Coder

- **Model:** Runtime-selected; not pinned
- **Responsibility:** Implements dashboard code and required support configuration, follows repository patterns, and validates behavior with explicit, testable results.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Designer

- **Model:** Runtime-selected; not pinned
- **Responsibility:** Creates the responsive, accessible Project Pulse interface with clear hierarchy, project cards, status badges, priority treatment, and consistent visual affordances.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

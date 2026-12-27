# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard project.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, turns their plans into phases, delegates work with clear file boundaries, and verifies the integrated result.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical implementation plan for the Orchestrator.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements dashboard code and required support configuration, follows repository patterns, and validates behavior with explicit, testable results.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Creates the responsive, accessible Project Pulse interface with clear hierarchy, project cards, status badges, priority treatment, and consistent visual affordances.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

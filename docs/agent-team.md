# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Designer, and Coder. It turns the implementation plan into delegated phases, assigns non-overlapping file scopes, and verifies the integrated result. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical, file-aware implementation plan. It does not write code. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Owns UI/UX, accessibility, information hierarchy, responsive behavior, and the polished Project Pulse dashboard styling. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and supporting configuration, validates behavior, and reports changes and remaining risks. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |

Orchestrator, Planner, Coder, and Designer.
The model assigned to each agent.
The responsibility of each agent.
The .github/agents/ file for each agent.
How the team will work together to build Project Pulse.
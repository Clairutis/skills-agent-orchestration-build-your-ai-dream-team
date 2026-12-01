# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, breaks the work into phased tasks, assigns file scopes, and verifies the integrated dashboard. It does not implement the work directly. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an implementation plan with file assignments and validation expectations. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines the dashboard UI/UX, accessibility, responsive layout, visual hierarchy, project cards, status badges, and Project Pulse styling direction. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard code and supporting runnable-app configuration within the file scope assigned by the Orchestrator, then validates the result. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |

## How the team will build Project Pulse

The Orchestrator will begin with the Planner to turn the Project Pulse requirements into ordered implementation steps, file assignments, dependencies, and validation expectations. The Designer will provide the dashboard's visual and accessibility direction, including project cards, status badges, readable spacing, priority treatment, and responsive behavior.

The Coder will implement the assigned static app files—`app/index.html`, `app/styles.css`, and `app/project-data.json`—plus the `.vscode/launch.json` configuration when assigned. The Orchestrator will keep implementation scopes separate, run independent work in parallel where safe, sequence dependent work, and verify the integrated dashboard. The final result will be validated through the **Run Project Pulse Dashboard** launch configuration, with the app served from `app/` and opened at `index.html`.

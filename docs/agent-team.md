# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
|---|---|---|---|
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; breaks the work into phases, delegates explicit file scopes, and verifies the integrated dashboard. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements application logic and support files with clear, testable code within the scope assigned by the Orchestrator. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Designs the dashboard experience and visual styling, with emphasis on usability, accessibility, hierarchy, responsiveness, and consistency. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |

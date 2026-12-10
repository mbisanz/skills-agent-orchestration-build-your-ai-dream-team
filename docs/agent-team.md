# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build. The repository's custom agent team separates planning, design, implementation, and coordination.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialist agents, divides the work into phases, delegates tasks with explicit file scopes, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and dependencies, identifies edge cases and risks, and creates a practical implementation plan with file assignments and dependencies. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash | Leads UI/UX, accessibility, information hierarchy, responsive behavior, visual clarity, and the Project Pulse dashboard styling. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 | Implements the application and support configuration, follows repository patterns, makes behavior deterministic and testable, and validates its changes. | `.github/agents/coder.agent.md` |

# Project Pulse implementation plan

## Summary

Build a polished, responsive static dashboard that helps contributors quickly see
which projects are active, who owns them, their status, recent activity, and
priority or risk. The dashboard will render project cards from
`app/project-data.json`, use accessible HTML and clear status/priority treatments,
and launch from VS Code with the **Run Project Pulse Dashboard** configuration.

## Ordered implementation phases

1. **Confirm the interface and data contract**
   - Planner and Orchestrator agree on the project fields, required CSS hooks,
     launch behavior, and validation criteria below.
   - Keep the required data fields (`name`, `owner`, `status`,
     `recentActivity`, and `priority`) consistent between the JSON and UI.

2. **Create design and independent support files in parallel**
   - Designer defines and implements the responsive dashboard styling in
     `app/styles.css`, including `.dashboard` and `.project-card`.
   - Coder creates `app/project-data.json` and `.vscode/launch.json` using the
     agreed data contract and launch behavior.
   - These assignments do not overlap. The shared selectors and schema are
     agreed in phase 1, so the work can proceed concurrently.

3. **Implement and integrate the dashboard page**
   - Coder creates `app/index.html`, linking `styles.css` and loading
     `project-data.json` to render visible project cards.
   - Use semantic structure, an exact page title of **Project Pulse**, and
     display the project name, owner, status, recent activity, and priority.
   - Handle a failed data load with a clear, accessible message rather than an
     empty dashboard.

4. **Integrate and validate**
   - Orchestrator checks that the page, styles, data, and launch configuration
     agree; Coder fixes integration issues in the assigned files.
   - Run the launch configuration and verify the browser shows the dashboard,
     not a directory listing. Review responsive behavior and accessibility.

## File assignments and responsibilities

| File | Owner | Assignment |
| --- | --- | --- |
| `app/index.html` | Coder | Create the semantic page titled **Project Pulse**. Reference `styles.css` and `project-data.json`; render each project as a `.project-card` and show its name, owner, status, recent activity, and priority. Include an accessible loading/error state for data loading. |
| `app/styles.css` | Designer | Create the polished visual system and responsive layout for the dashboard and cards. Include `.dashboard` and `.project-card`, clear status/priority treatments, readable spacing and contrast, rounded corners, and shadows. |
| `app/project-data.json` | Coder | Supply valid JSON with a top-level `projects` array. Every project must have `name`, `owner`, `status`, `recentActivity`, and `priority`; provide realistic, contributor-friendly content. Include a short `summary` field if needed to fulfill the brief's short-summary goal. |
| `.vscode/launch.json` | Coder | Add strict JSON configuration named **Run Project Pulse Dashboard**. Run `python3 -m http.server 5500` with working directory `${workspaceFolder}/app`; configure `serverReadyAction` to open `http://localhost:%s/index.html`. Do not open the app directory root. |

**Designer:** Own visual and accessibility decisions and the implementation of
`app/styles.css`. Provide the class/visual contract before integration; do not
edit the Coder-owned HTML, data, or launch configuration.

**Coder:** Own `app/index.html`, `app/project-data.json`, and
`.vscode/launch.json`; integrate the Designer's agreed CSS contract, implement
data loading and visible cards, and validate the runnable result. Do not edit
the Designer-owned stylesheet unless the Orchestrator explicitly reassigns it.

**Orchestrator:** Coordinate phase boundaries, keep file ownership explicit,
resolve integration issues, and verify the complete launch-to-dashboard flow.

## Dependencies and parallel work decisions

- Phase 1 precedes implementation: the JSON fields, required selectors, and
  launch target are shared interfaces.
- In phase 2, Designer's stylesheet and Coder's data/configuration work can run
  in parallel because they have distinct file scopes and use the agreed
  contracts.
- `app/index.html` depends on the JSON schema and the stylesheet's class
  contract, so Coder integrates it after those are established. The agreed
  selectors can allow implementation to start before the stylesheet is fully
  polished, but final integration waits for both.
- End-to-end validation depends on all four files being present.
- No package installation is planned; the app is static and the launch server
  uses Python's standard-library HTTP server.

## Validation expectations

- Parse `app/project-data.json` and `.vscode/launch.json` as strict JSON.
- Confirm the JSON has a top-level `projects` array and every entry has
  `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Check that `app/index.html` has the exact title **Project Pulse**, references
  both `styles.css` and `project-data.json`, and renders cards with the
  `project-card` class and the required visible project fields.
- Check that `app/styles.css` contains `.dashboard`, `.project-card`,
  `border-radius`, and `box-shadow`, with responsive layout rules.
- Check that the launch configuration has the exact name, command, app working
  directory, and `serverReadyAction` URL. Start it from VS Code and confirm the
  browser opens `/index.html` and displays project cards.
- Manually review narrow and wide layouts, text contrast, semantic heading
  order, keyboard/screen-reader usability, and the data-load error state.

## Risks and mitigations

- **Static JSON is not rendered by HTML alone.** Load it from the page and render
  cards after a successful response; serve the app over HTTP as configured
  rather than opening the HTML directly as a local file.
- **Port 5500 may already be occupied, or Python may be unavailable.** Confirm
  the launch in the target Codespace and report environment-specific blockers;
  keep the port and command deterministic as required by the exercise.
- **Status and priority values may be ambiguous.** Use a small, consistent set
  of human-readable values and ensure labels remain understandable without
  color.
- **The summary requirement is not in the required field list.** Include a
  concise `summary` field as optional additional project data unless the
  exercise's exact schema is intended to prohibit extra fields.

## Open questions

- Should the short contributor-friendly summary be a required `summary` field
  in every project, or is the combination of status and recent activity
  sufficient? Recommended default: include `summary`.
- Are the sample projects and status/priority vocabulary prescribed elsewhere?
  If not, choose a small representative set and document the vocabulary in the
  UI or data.

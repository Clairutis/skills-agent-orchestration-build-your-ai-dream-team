# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse dashboard as a lightweight static web app using the existing custom-agent team. The Orchestrator will coordinate the work, the Designer will own the dashboard experience and visual direction, and the Coder will implement the HTML, CSS, JSON data, and VS Code launch configuration.

## Implementation phases

1. **Create the project data**
   - Coder responsibility: create `app/project-data.json`.
   - Use a top-level `projects` array.
   - Each project must include `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Include enough varied project examples to demonstrate active statuses and priority levels.

2. **Define the dashboard structure**
   - Coder responsibility: create `app/index.html`.
   - Build the semantic page structure and deterministic dashboard hooks, including `.dashboard` and `.project-card`.
   - Reference `app/styles.css` and load `app/project-data.json` from the page.
   - Render project cards and status, owner, activity, and priority information in a contributor-friendly layout.

3. **Apply the visual design**
   - Designer responsibility: provide the layout, information hierarchy, accessibility, responsiveness, spacing, color, badge, card, and priority treatment.
   - Coder responsibility: implement the approved direction in `app/styles.css`.
   - Keep the first view clearly identifiable as Project Pulse.

4. **Create the runnable launch configuration**
   - Coder responsibility: create `.vscode/launch.json`.
   - Use the exact launch name `Run Project Pulse Dashboard`.
   - Set the working directory to `${workspaceFolder}/app`, serve `app/`, open `index.html`, and avoid opening a directory listing.

5. **Integrate and validate**
   - Orchestrator responsibility: verify that the data, markup, styling, and launch configuration work together.
   - Validate the dashboard through the VS Code launch configuration and inspect the final files.

## File assignments

| File | Primary owner | Responsibilities |
| --- | --- | --- |
| `app/project-data.json` | Coder | Define the top-level `projects` array and deterministic project records. |
| `app/index.html` | Coder | Provide the dashboard structure, loading behavior, project-card rendering hooks, and references to styles and data. |
| `app/styles.css` | Coder | Implement the Designer's responsive, accessible layout and visual treatment. |
| `.vscode/launch.json` | Coder | Define the `Run Project Pulse Dashboard` launch command and open `index.html` from `app/`. |

## Agent responsibilities

- **Orchestrator:** Coordinate phases, preserve separate file ownership, delegate design and implementation, resolve dependencies, integrate the result, and report validation outcomes.
- **Designer:** Decide layout, information hierarchy, accessibility, responsive behavior, typography, spacing, badges, card treatment, and priority affordances.
- **Coder:** Implement the static app and launch configuration using clear, deterministic, testable code and explicit JSON structure.
- **Planner:** Establish the plan, file assignments, dependencies, parallel work decisions, and validation expectations.

## Dependencies

- `app/index.html` depends on the structure and field names established in `app/project-data.json`.
- `app/index.html` depends on `app/styles.css` for the final visual layout.
- `app/styles.css` should follow the Designer's decisions but can be authored after the dashboard's structural requirements are understood.
- `.vscode/launch.json` depends on `app/index.html` existing and must target the `app/` directory.
- Integration validation depends on all four implementation files being present.

## Parallel work decisions

The following work may run in parallel because it has separate file scopes and no conflicting writes:

- Designer may prepare the layout and accessibility direction while the Coder creates `app/project-data.json`.
- Coder may create `app/project-data.json` and draft `app/index.html` only after the required project fields are fixed.

The following work must remain sequential:

- `app/styles.css` should follow the approved Designer direction.
- The Coder should finish the data and markup structure before validating data rendering in `app/index.html`.
- `.vscode/launch.json` should be created or updated after the app entry file is defined.
- Integration validation must happen after HTML, CSS, JSON, and launch configuration are complete.

## Validation expectations

- Parse `app/project-data.json` and confirm it has a top-level `projects` array.
- Confirm every project record contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Confirm `app/index.html` contains the dashboard structure and `.dashboard` styling hook.
- Confirm project cards use the `.project-card` styling hook and display the required project information.
- Confirm the page uses a polished, readable, responsive layout with clear status badges and priority treatment.
- Confirm the VS Code launch configuration is valid strict JSON.
- Confirm the launch name is exactly `Run Project Pulse Dashboard`.
- Confirm the launch configuration uses `${workspaceFolder}/app` as its working directory and opens `index.html`.
- Open the dashboard through that launch configuration and confirm it displays the Project Pulse UI rather than a directory listing.
- Review desktop and narrow viewport layouts for readability and overflow.

## Edge cases

- Missing or malformed JSON should not leave the UI without an explicit, understandable fallback.
- Status and priority values should have readable text and not rely on color alone.
- Project-card content should remain readable for long names, owners, or activity text.
- The layout should reflow without horizontal overflow on narrow screens.

## Open questions

- No source for a final project dataset is specified, so the Coder may use representative deterministic sample projects.
- The launch configuration may use a VS Code-supported static server command available in the environment; the Coder should prefer a deterministic command and port.

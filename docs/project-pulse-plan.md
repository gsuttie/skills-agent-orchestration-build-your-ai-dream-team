# Project Pulse dashboard implementation plan

## Goal

Build Mona's Project Pulse dashboard as a static app that gives contributors a quick view of project owners, status, recent activity, priority, and summaries. Use accessible, responsive project cards and provide a VS Code launch configuration that opens the dashboard.

## File assignments

| File | Owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Create the semantic dashboard markup and render project data, including loading, empty, and error states. |
| `app/styles.css` | Designer | Create the responsive visual design, card and badge styles, and accessible interaction states. |
| `app/project-data.json` | Coder | Create realistic sample projects using the shared data contract. |
| `.vscode/launch.json` | Coder | Configure **Run Project Pulse Dashboard** to serve the app and open `index.html`. |

The Designer reviews markup and content and recommends changes; the Coder makes any HTML or data changes. The Coder checks that the markup matches the Designer's CSS. Each agent edits only its assigned files.

## Shared contract

Agree on this contract before implementation so the agents can work independently:

- `project-data.json` contains a `projects` array. Each project has string fields `name`, `owner`, `status`, `recentActivity`, and `priority`, with an optional `summary`.
- Sample data covers statuses **On Track**, **At Risk**, **Blocked**, and **Completed**, and priorities **High**, **Medium**, and **Low**. These values are working assumptions, not additional product requirements.
- Use `.dashboard` for the main container, `.dashboard-header` for its heading, `.project-grid` for the cards, and `.project-card` for each card. Use `.project-card__title`, `.project-card__owner`, `.project-card__summary`, and `.project-card__activity` for card content.
- Use `.badge` plus status and priority variants such as `.badge--status-at-risk` and `.badge--priority-high`. Unknown values receive neutral styling. Use `.dashboard-message` and `.dashboard-message--error` for feedback.
- Use visible text labels as well as color for status and priority. Render data as text, not HTML.

## Implementation

1. **Designer — styling:** Create `app/styles.css` using the shared hooks. Give the dashboard a clear information hierarchy, readable typography, rounded cards, shadows, status and priority badges, and a responsive grid. Account for narrow screens, long text, visible focus, contrast, and reduced motion.
2. **Coder — data and markup:** Create `app/project-data.json` with representative projects. Create `app/index.html` with a page title, heading, stylesheet link, and semantic card container. Fetch the JSON using a relative URL, render the fields with DOM APIs and `textContent`, and show clear loading, empty, and error states. Handle failed requests, invalid data, missing fields, and unexpected status or priority values.
3. **Coder — launch:** Create strict JSON in `.vscode/launch.json`. Define **Run Project Pulse Dashboard** with `cwd` set to `${workspaceFolder}/app`, serve the app over HTTP, and open `index.html` rather than a directory listing. A `node-terminal` launch running `python3 -u -m http.server 5500` with a `serverReadyAction` is one approach; verify it in the Codespace.
4. **Integration:** Once both agents finish, compare the HTML classes and data fields against the shared contract. The Designer reviews accessibility and visual hierarchy; the Coder reviews rendering and launch behavior. Assign any fixes back to the owner of each file.
5. **Validation:** Run the checks below, resolve issues, and report results and any remaining limitations.

## Dependencies and parallel work

- The shared class and data contract must be settled before the Designer and Coder start.
- The Designer can create `app/styles.css` **in parallel** with the Coder creating `app/project-data.json`, `app/index.html`, and `.vscode/launch.json`; their file assignments do not overlap.
- The HTML depends on the JSON field names and CSS hooks. The launch configuration can be written independently, but its end-to-end behavior depends on the completed app.
- Integration review waits for both agents. CSS fixes and HTML/data fixes can then run in parallel if their file scopes remain separate. Final validation follows integration and fixes.

## Validation expectations

- Parse both JSON files with `python3 -m json.tool`.
- Check that every sample project has the required fields and that the markup and CSS use matching hooks.
- Serve `app/` over HTTP and verify that `index.html`, `styles.css`, and `project-data.json` load. Check that project cards show owners, statuses, recent activity, and priorities.
- Exercise loading, empty, failed-fetch, and malformed-data states; confirm missing fields and unknown badge values are handled without breaking the page.
- In the Codespace, run **Run Project Pulse Dashboard** and verify that it opens the dashboard rather than a directory listing. If automatic opening fails, check the forwarded port and report the limitation.
- Inspect desktop and narrow layouts, heading order, keyboard focus, readable contrast, and status and priority labels. Stop any test server afterwards.

# Project Pulse final handoff

Mona's Project Pulse dashboard is a static app. It shows each project's owner, status, recent activity, and priority as responsive cards.

## Agent team contributions

| Agent | What it did |
|---|---|
| Orchestrator | Coordinated the work. It split the work into phases, gave each agent its own files, and ran the final checks. |
| Planner | Wrote the plan in `docs/project-pulse-plan.md`, including file owners, the shared class and data contract, and the checks to run. |
| Designer | Made `app/styles.css`: design tokens, rounded cards with shadows, status and priority badges, a responsive grid, focus styles, and support for reduced motion and forced colors. |
| Coder | Made the data (`app/project-data.json`), the HTML (`app/index.html`), and the launch configuration (`.vscode/launch.json`). It then fixed the class names so the HTML matched the CSS. |

## Deliverables

- `app/index.html`: page markup and an inline script. The script fetches `project-data.json` and builds `.project-card` elements with DOM APIs and `textContent`. It also shows loading, empty, and error messages.
- `app/styles.css`: the dashboard styles.
- `app/project-data.json`: six sample projects under `"projects"`. Together they cover every status and every priority.
- `.vscode/launch.json`: the launch configuration **"Run Project Pulse Dashboard"**.

## How to run

1. In VS Code, open **Run and Debug** and select **"Run Project Pulse Dashboard"**. Then press Start.
2. It runs `python3 -m http.server 5500` from `${workspaceFolder}/app`. When the server prints its startup line, VS Code should open `http://localhost:5500/index.html`.
3. If no browser opens, go to the **Ports** tab. Find port **5500** and open its forwarded address in a browser. Add `/index.html` to the address if needed.
4. To stop the server, stop the debug session or press Ctrl+C in its terminal.

## Dashboard validation

Run on 2026-12-31 in the Codespace.

| Check | Result |
|---|---|
| `python3 -m json.tool app/project-data.json` | PASS |
| `python3 -m json.tool .vscode/launch.json` | PASS |
| All 6 projects have non-empty string `name`, `owner`, `status`, `recentActivity`, and `priority` under `"projects"` | PASS. `summary` is optional and is missing for "Release Notes Generator". The page handles this. |
| `index.html` has the exact `<title>Project Pulse</title>` and references `styles.css` and `project-data.json` | PASS |
| `index.html` renders `.project-card` elements that show status, recent activity, and priority | PASS (checked in the code and with a stub DOM, below) |
| No `innerHTML`, `outerHTML`, `insertAdjacentHTML`, or `document.write` in `index.html` | PASS. Data is set with `textContent` only. |
| The inline script parses (`node --check`, Node v22.15.0) | PASS |
| `styles.css` has `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive `@media` rules | PASS |
| `launch.json` name, command, `cwd`, and `serverReadyAction.uriFormat` (`http://localhost:%s/index.html`) | PASS. The pattern is `port ([0-9]+)`. |
| Every class used in `index.html` has a selector in `styles.css` | PASS. 41 classes were checked, including the status and priority classes the script builds at runtime. None were missing. |
| Served `app/` on port 5500 and requested each file with curl | PASS. `index.html`, `styles.css`, and `project-data.json` each returned 200. |
| The server's startup line matches `port ([0-9]+)` | PASS. Line: `Serving HTTP on 0.0.0.0 port 5500 (http://0.0.0.0:5500/) ...` |
| Server stopped afterwards | PASS. The process is gone, port 5500 is free, and curl gets no response. |
| Ran the inline script against a minimal stub DOM with the real JSON | PASS. It rendered 6 cards and hid the loading message. |
| `scripts/validate-exercise.sh` | 110 PASS, 2 FAIL (exit code 1). Details below. |
| Real browser rendering | NOT VERIFIED. No headless browser is installed. |
| The VS Code **Run and Debug** launch and its automatic browser opening | NOT VERIFIED. This needs the VS Code UI. |

### Failures from `scripts/validate-exercise.sh`

Neither failure is a dashboard defect. Both are checks on the template repository itself:

- `Learner answer files are tracked in the template`. This learner working copy tracks the app and docs files in git, so the check fails as expected.
- `README explains Project Pulse story`. `README.md` does not contain the text "Project Pulse".

## Learner handoff

### Next steps

1. Run **"Run Project Pulse Dashboard"** from Run and Debug. Check that the dashboard opens, not a directory listing.
2. Check the layout in a browser at desktop and narrow widths. Also check keyboard focus and color contrast.
3. Test the other page states by temporarily editing a copy of the data: an empty `projects` array, bad JSON, and a missing file. Each should show the matching message.
4. Use Copilot CLI to review and commit the changes when you're ready.

### Known limitations

- Each card shows status and priority twice: as badges in the card header and as labeled rows (Status and Priority) in the card's details list. This was intentional, but you may want to remove one.
- Browser rendering and the VS Code launch were not verified (no headless browser, no VS Code UI). The card rendering check used a stub DOM, not a real browser.
- `launch.json` runs `python3 -m http.server 5500` without `-u`, but the plan suggested `-u`. In the integrated terminal the startup line should still appear right away. If the browser doesn't open automatically, use the Ports tab fallback above.
- The page loads its data with `fetch`, so it must be served over HTTP. Opening `index.html` directly from disk shows the error message.
- The empty, error, and invalid-data states were checked by reading the code only, not by running them.
- The card's colored top bar may use the CSS `:has()` selector, which older browsers don't support. The status classes the script adds cover this.

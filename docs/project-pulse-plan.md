# Project Pulse implementation plan

## Goal

Build Mona's Project Pulse as a small, responsive static dashboard that helps contributors see active projects, owners, status, recent activity, priority or risk, and a short summary at a glance. Opening the VS Code **Run Project Pulse Dashboard** configuration must show `app/index.html`, not a directory listing.

## Responsibilities and file ownership

| Owner | Responsibility | Files |
| --- | --- | --- |
| Orchestrator | Use this plan to sequence work, pass the design contract to Coder, resolve integration issues, and report validation and handoff. | Coordinates; no implementation files |
| Designer | Define the information hierarchy, responsive card layout, typography, status/priority treatments, accessible color and focus states, and the CSS class contract. Implement polished styling with clear spacing, rounded cards, and restrained shadows. | `app/styles.css` |
| Coder | Implement semantic, accessible page markup; load and render project data; handle loading, empty, and fetch-error states; add the project data and runnable preview configuration; integrate the Designer's class contract. | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` |

Keep ownership distinct: Designer edits only the stylesheet; Coder edits the other three files. Agree on `.dashboard` and `.project-card` (plus any status/priority hooks) before parallel implementation so the HTML and CSS integrate without competing edits.

## Ordered phases and dependencies

1. **Confirm the contract.** Orchestrator reviews `.github/project-pulse-brief.md` and this plan. Designer specifies the page hierarchy and stable class hooks; Coder confirms the JSON fields, rendering approach, and launch behavior. No application files need to change in this coordination step.
2. **Build independent pieces in parallel.** Designer creates `app/styles.css` against the agreed hooks. At the same time, Coder creates `app/project-data.json` and `.vscode/launch.json`; these do not depend on the finished stylesheet.
3. **Implement and integrate the page.** After the design contract and data shape are settled, Coder creates `app/index.html`: reference `styles.css` and `project-data.json`, load JSON with browser-native JavaScript, and render a visible `.project-card` per project. Show each project's name, owner, status, `recentActivity`, priority, and contributor-friendly summary. Use semantic landmarks and headings, readable status text in addition to color, and DOM text APIs rather than treating data as HTML.
4. **Review the integrated dashboard.** Orchestrator checks the three app files against the brief and Designer's contract, asks for focused fixes within the same file ownership, and performs the validation below.

### Parallel versus sequential work

- **Parallel:** Once the class/data/launch contracts are agreed, Designer can work on `app/styles.css` while Coder works on `app/project-data.json` and `.vscode/launch.json`. The files are disjoint and these tasks have no runtime dependency on each other.
- **Sequential:** Coder should begin/finalize `app/index.html` after the Designer has shared the class contract and the data shape is fixed. Final integration and preview validation follow completion of all four files. Avoid parallel edits to the same file.

## File-level implementation notes

- **`app/index.html` — Coder:** Use an accessible document title and visible “Project Pulse” heading; include a main dashboard region and project-list container. Link `styles.css`, fetch `project-data.json` relative to the page, and render cards from the `projects` array. Include visible loading, no-projects, and fetch/invalid-data feedback. Keep labels and status meaning available without relying on color alone.
- **`app/styles.css` — Designer:** Provide a polished first view with a clear title and responsive project-card grid, readable spacing and type, strong contrast, visible keyboard focus, and distinct status/priority treatments. Include `.dashboard` and `.project-card`, `border-radius`, and `box-shadow`; adapt to narrow screens and respect reduced-motion preferences if using transitions.
- **`app/project-data.json` — Coder:** Use strict JSON with a top-level `projects` array and several representative projects. Each object must include `name`, `owner`, `status`, `recentActivity`, and `priority`. Include a concise `summary` for the contributor-friendly overview; keep status and priority values consistent and understandable.
- **`.vscode/launch.json` — Coder:** Use strict JSON without comments. Add a configuration named **Run Project Pulse Dashboard** that runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`. Configure `serverReadyAction` to open `http://localhost:%s/index.html`, ensuring the preview targets the page rather than the directory root.

## Dependencies

The app requires no JavaScript or CSS framework, package manager, or added project dependencies. Use browser-native HTML/CSS/JavaScript and the existing Python 3 standard-library HTTP server for preview. Serving over HTTP is important because browser `fetch()` of the JSON data may be blocked when opening the HTML directly as a `file://` URL. VS Code and a browser are needed to exercise the launch configuration.

## Validation expectations

1. Parse both JSON files: `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`.
2. Inspect the page and stylesheet for the required links, `.dashboard` and `.project-card` hooks, and rendered `status`, `recentActivity`, and `priority` fields. Confirm each project record has all required fields and a summary.
3. Start **Run Project Pulse Dashboard** in VS Code. Confirm it opens `index.html`, loads the JSON without console/network errors, and shows multiple readable cards. Check a narrow viewport, keyboard focus, and the no-projects or data-load error presentation.
4. Stop the preview server after checking it. The repository's Step 3 workflow performs file, keyphrase, and JSON syntax checks; it does not launch the app, so the manual preview check remains necessary.

## Assumptions

Project count and example project names are not specified; use a few realistic sample entries. Keep the implementation static and dependency-free. If the Python server's startup output differs in a learner's environment, adjust the launch readiness pattern while preserving the required app working directory and `index.html` URL.

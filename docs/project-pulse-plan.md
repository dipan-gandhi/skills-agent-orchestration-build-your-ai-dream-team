# Project Pulse implementation plan

## Goal

Build a lightweight static dashboard for Mona's team so contributors can quickly
see active projects, owners, status, recent activity, priority or risk, and
contributor-friendly project summaries. The result should be an accessible,
responsive, polished card-based UI and a predictable VS Code preview.

## Phases and file assignments

### 1. Confirm data shape and dashboard structure

- **Planner:** Research existing repository conventions and confirm the brief's
  requirements, file ownership, dependencies, risks, and validation.
- **Designer:** Define the page hierarchy, project-card content, status and
  priority visual treatments, responsive behavior, and accessibility
  expectations. Return guidance for the implementation files without editing
  files owned by Coder.
- **Files:** No implementation files need to be created in this phase.

### 2. Build the dashboard

- **Coder:** Create `app/project-data.json` with a top-level `projects` array.
  Each project object must include `name`, `owner`, `status`,
  `recentActivity`, and `priority`. Include concise summaries in the data so
  the dashboard can give contributors useful context.
- **Coder:** Create `app/index.html` with the exact title `Project Pulse`,
  accessible semantic structure, a reference to `styles.css`, and rendering
  logic that loads `project-data.json` and displays visible project cards.
  Each card must show the project's name, owner, status, recent activity,
  priority, and summary, and use the `project-card` class.
- **Designer:** Review the experience against the approved design direction
  and provide feedback. If implementation changes are needed, coordinate with
  Coder rather than editing the same files concurrently.
- **Files:** `app/index.html`, `app/project-data.json`.

### 3. Style the dashboard and configure preview

- **Designer:** Own the dashboard styling and implement the visual direction.
- **Files:** `app/styles.css` should include `.dashboard` and `.project-card`
  selectors, clear status and priority treatments, readable spacing,
  responsive layout, rounded corners, and shadows. Maintain adequate contrast,
  visible focus states, and usable behavior at narrow viewport widths.
- **Coder:** Create `.vscode/launch.json` as strict JSON with a
  `Run Project Pulse Dashboard` configuration. Set its working directory to
  `${workspaceFolder}/app`, serve the app with `python3 -m http.server 5500`,
  and configure `serverReadyAction` to open
  `http://localhost:%s/index.html`.
- **Files:** `app/styles.css`, `.vscode/launch.json`.

### 4. Integrate and validate

- **Orchestrator:** Review the integrated app against the brief, resolve
  cross-file gaps by assigning narrowly scoped follow-up work, and report the
  result.
- **Coder:** Fix implementation or launch issues in the assigned files.
- **Designer:** Review visual hierarchy, accessibility, responsive behavior,
  and consistency with the design direction.
- **Files:** Any follow-up must be limited to the specific files assigned to
  the responsible agent; coordinate sequentially if a file's ownership must
  change.

## Dependencies and parallel work

- `app/project-data.json` defines the records that `app/index.html` must load;
  agree on the schema before connecting the renderer.
- `app/index.html` and `app/project-data.json` can be created in parallel once
  the data shape and required fields are agreed. Integration depends on both.
- `app/styles.css` can be developed in parallel with the HTML and JSON after
  the agreed class hooks and structure are established. Designer owns the CSS;
  Coder owns the HTML and data to avoid conflicting edits.
- `.vscode/launch.json` can be prepared independently of the app content, but
  end-to-end preview validation depends on `app/index.html` and its assets
  being present.
- Integration and browser preview are sequential: run them after the assigned
  files are complete, then route any fixes to the owner of the affected file.

## Edge cases and risks

- Handle a failed JSON fetch or malformed data with a clear, user-visible
  message rather than leaving an empty dashboard.
- Handle an empty `projects` array with an explicit empty state.
- Keep status and priority text visible so meaning is not conveyed by color
  alone.
- Ensure long names, summaries, and activity text wrap without breaking the
  card layout.
- Use semantic headings and accessible labels; ensure keyboard focus is
  visible and text/background contrast remains readable.
- Keep the launch configuration valid JSON and ensure it opens `index.html`
  rather than the server's directory listing.
- The brief does not prescribe a project count or specific sample project
  records; use representative, clearly fictional examples unless product data
  is supplied.

## Validation expectations

- Confirm `app/index.html` has the exact `Project Pulse` title, references
  `styles.css` and `project-data.json`, and renders cards with the
  `project-card` class and all required project fields.
- Parse `app/project-data.json` as JSON; verify it has a top-level `projects`
  array and every record has `name`, `owner`, `status`, `recentActivity`, and
  `priority`.
- Confirm `app/styles.css` contains `.dashboard` and `.project-card`, includes
  rounded corners and shadows, and provides a responsive, readable layout.
- Parse `.vscode/launch.json` with a JSON parser; verify the launch name,
  `${workspaceFolder}/app` working directory, server command, and URL ending
  in `/index.html`.
- Run **Run Project Pulse Dashboard** and verify the browser displays the UI,
  project data loads, cards remain usable at a narrow viewport, and no
  directory listing or console errors appear.
- Run any repository validation relevant to the changed files.

## Open questions

- Which real project records, owners, summaries, and priorities should replace
  representative sample data?
- Should status and priority use a fixed vocabulary, or should the data allow
  arbitrary labels?

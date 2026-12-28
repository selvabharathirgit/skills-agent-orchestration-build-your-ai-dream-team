# Project Pulse Implementation Plan

## Summary

Build a small, static Project Pulse dashboard that helps contributors quickly understand active projects, ownership, status, recent activity, priority, and contributor-friendly summaries.

The implementation will use:

- `app/index.html` for dashboard structure and rendering
- `app/styles.css` for responsive visual design
- `app/project-data.json` for deterministic project data
- `.vscode/launch.json` for the **Run Project Pulse Dashboard** preview configuration

The Orchestrator should coordinate the Designer and Coder while keeping their file ownership explicit and non-overlapping.

## Ordered implementation steps

### 1. Confirm requirements and file ownership

**Owner:** Orchestrator  
**Files:** None

- Read `.github/project-pulse-brief.md` and this plan.
- Confirm that the output remains a static app with no build system or backend.
- Assign the Designer and Coder the scopes listed below.
- Preserve the required launch configuration name and target behavior.

### 2. Establish the data contract

**Owner:** Coder  
**Files:** `app/project-data.json`

Create valid JSON with a top-level `projects` array. Every project should include:

- `name`
- `owner`
- `status`
- `recentActivity`
- `priority`

Use several realistic example projects so the dashboard demonstrates multiple statuses and priority levels. Keep values deterministic and contributor-friendly.

The brief requests a short contributor-friendly summary but does not list a required `summary` field in the schema. Prefer adding an optional `summary` field if the UI uses it; otherwise derive the short description from existing data without making the required fields ambiguous.

### 3. Define the visual and accessibility direction

**Owner:** Designer  
**Files:** Design guidance for `app/index.html` and implementation of `app/styles.css`

The Designer should establish:

- Clear Project Pulse heading and supporting context
- Readable information hierarchy
- Visible project cards
- Status badges
- Clear priority or risk treatment
- Consistent spacing and typography
- Responsive behavior for narrow and wide screens
- Sufficient color contrast
- Semantic HTML expectations
- Keyboard-accessible controls and focus states where applicable
- Mobile-friendly card layout without horizontal scrolling

The stylesheet must include deterministic hooks such as:

- `.dashboard`
- `.project-card`

It should also provide polished visual treatment using rounded corners, shadows, readable spacing, and responsive layout rules.

### 4. Implement the dashboard structure and rendering

**Owner:** Coder  
**Files:** `app/index.html`

Create the dashboard page and:

- Set an appropriate document title containing Project Pulse.
- Link `styles.css`.
- Load `project-data.json`.
- Render project cards showing each project’s name, owner, status, recent activity, and priority.
- Display the optional contributor-friendly summary when present.
- Use semantic elements and accessible labels.
- Include a clear loading state.
- Include a user-visible error state if the JSON cannot be loaded or parsed.
- Avoid relying on a server directory listing.
- Keep the implementation self-contained; do not introduce an unassigned JavaScript file.

The markup should visibly contain project-card structures and connect them to the stylesheet.

### 5. Add the runnable preview configuration

**Owner:** Coder  
**Files:** `.vscode/launch.json`

Create strict JSON with no comments. Add a configuration named exactly:

> Run Project Pulse Dashboard

The configuration should:

- Serve from `${workspaceFolder}/app`
- Open `index.html`
- Use a deterministic local port or port placeholder
- Open the dashboard page rather than the app directory
- Match the available VS Code browser/server tooling in the Codespace
- Avoid requiring a separate build step

If the selected server/debugger extension is not guaranteed to be installed, document that risk in the handoff and use the most broadly supported configuration available in the repository environment.

### 6. Integrate and review

**Owner:** Orchestrator with Designer and Coder  
**Files:** All assigned files

Review the integrated result for:

- Consistent field names between JSON and HTML rendering
- Correct stylesheet and data references
- Visible cards and required project fields
- Responsive layout
- Accessible status and priority presentation
- Correct launch working directory and URL
- No overlapping or unassigned generated files
- No accidental server directory listing

The Designer should review visual and accessibility quality. The Coder should resolve implementation, parsing, and launch issues. The Orchestrator should make final integration decisions.

## File assignments

| File | Primary owner | Responsibilities |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic dashboard structure, data loading, project-card rendering, loading/error states, stylesheet and JSON references |
| `app/styles.css` | Designer | Layout, typography, spacing, responsive behavior, status/priority presentation, `.dashboard`, `.project-card`, rounded corners, shadows, focus and contrast treatment |
| `app/project-data.json` | Coder | Valid top-level `projects` array and deterministic project records using the required fields |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration named **Run Project Pulse Dashboard**, serving from `app/` and opening `index.html` |

The Designer may provide markup and content guidance for `app/index.html`, but should not directly modify it unless the Orchestrator explicitly assigns that work. The Coder should not modify design-only CSS decisions unless requested by the Designer or Orchestrator.

## Designer responsibilities

- Define information hierarchy and card composition.
- Ensure status and priority are understandable without color alone.
- Specify responsive layout behavior.
- Provide accessible typography, contrast, focus, and semantic guidance.
- Implement polished styling in `app/styles.css`.
- Confirm that the first viewport clearly looks like a Project Pulse dashboard.
- Report design decisions, tradeoffs, and visual validation recommendations.

## Coder responsibilities

- Implement the static dashboard in `app/index.html`.
- Create valid, representative data in `app/project-data.json`.
- Connect the page to the stylesheet and JSON data.
- Render project cards with required fields.
- Handle loading, malformed data, and fetch failures clearly.
- Create `.vscode/launch.json` as strict JSON.
- Configure the app to serve from `app/` and open `index.html`.
- Validate JSON, references, rendering behavior, and launch configuration.
- Report changed files, validation performed, and remaining risks.

## Dependencies

1. The project brief and data contract must be understood before implementation.
2. The Designer’s hierarchy and responsive decisions should guide the HTML structure and CSS.
3. The JSON field names must be finalized before the Coder completes rendering logic.
4. The HTML structure and CSS hooks must agree before visual integration review.
5. The launch configuration depends on the final location of `index.html`.
6. Final validation depends on all four implementation files existing.

## Parallel work decisions

The following work can run in parallel after requirements and ownership are confirmed:

- Designer develops and implements `app/styles.css`.
- Coder creates `app/project-data.json`.
- Coder drafts the initial `app/index.html` structure and rendering approach.

These tasks are safe to parallelize only if the expected CSS hooks and JSON field names are agreed first.

The following work must remain sequential:

1. Requirements and ownership review.
2. Data contract and CSS hook agreement.
3. HTML/data integration.
4. Launch configuration creation or final adjustment.
5. Integrated visual, functional, and launch validation.
6. Final handoff.

The Designer and Coder should not concurrently edit the same file. Any changes to `app/index.html` after the Designer’s guidance should be owned by the Coder unless the Orchestrator explicitly reassigns the file.

## Edge cases and risks

- `project-data.json` is missing, malformed, or has no `projects` array.
- A project is missing a required field or contains an unexpected value.
- Status or priority values are empty or unknown.
- Recent activity text is too long and disrupts card layout.
- The optional summary field is absent.
- Status and priority rely only on color and become inaccessible.
- The layout overflows on narrow screens.
- The JSON path is incorrect when the app is opened through the configured server.
- Opening `app/` instead of `app/index.html` displays a directory listing.
- Browser fetch behavior may fail if the file is opened directly with `file://`; validation should use the configured local server.
- The chosen VS Code launch/debug configuration may depend on an extension unavailable in the Codespace.
- A fixed port may already be occupied.
- The dashboard may render empty content if fetch or parsing errors are not surfaced.
- Browser console errors may be hidden unless explicitly checked.
- The brief’s mention of contributor-friendly summaries conflicts with the minimum required JSON schema; treat `summary` as optional unless the Orchestrator confirms otherwise.

## Validation expectations

### Static validation

- Confirm all required files exist.
- Parse `app/project-data.json` successfully.
- Parse `.vscode/launch.json` as strict JSON.
- Confirm `app/index.html` references `styles.css` and `project-data.json`.
- Confirm the page contains Project Pulse text and project-card markup.
- Confirm the stylesheet contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Confirm the data contains the top-level `projects` key and required fields.
- Confirm `.vscode/launch.json` contains **Run Project Pulse Dashboard** and `index.html`.

### Functional validation

- Start the app using **Run Project Pulse Dashboard**.
- Verify the working directory is `app/`.
- Verify the browser opens `index.html`, not a directory listing.
- Verify project cards render from JSON.
- Verify owner, status, recent activity, and priority are visible.
- Verify loading and data-load error states are understandable.
- Check browser console output for errors.

### Visual and accessibility validation

- Inspect desktop and narrow viewport layouts.
- Confirm readable spacing and no horizontal scrolling.
- Confirm status and priority remain understandable without color alone.
- Check keyboard focus visibility.
- Check heading order, meaningful labels, and semantic structure.
- Confirm sufficient contrast for text, badges, and controls.

## Open questions

- Should `summary` be a required project-data field, or remain optional because it is absent from the formal schema?
- Which VS Code browser/server debugger extension is guaranteed in the Codespace for `launch.json`?
- Should status and priority use a fixed vocabulary such as `Active`, `At risk`, `Blocked`, `High`, and `Low`?
- Should the dashboard include filtering or sorting, or remain a read-only static overview?
- What local port should the launch configuration prefer if the default port is occupied?
- Is JavaScript expected to remain inline in `app/index.html`, or may the Coder create an additional script file? The current scope should assume no additional file unless explicitly approved.
- Does the Orchestrator need a separate final review artifact, or will validation be summarized in the later `docs/final-handoff.md` file?

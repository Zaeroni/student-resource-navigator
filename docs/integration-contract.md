# Integration Contract: Student Resource Navigator (Team 1)

## Purpose

This document describes how the Student Resource Navigator connects to the Student Success Hub and to the other two components. It lists our entry point, the hub location, the shared data format, and how users get back to the hub.

## Entry points

- Repository: https://github.com/Zaeroni/student-resource-navigator
- Navigator entry page: `index.html` (repository root)
- Hub entry page: `student-success-hub/index.html` (same repository)
- Navigator demo URL: https://zaeroni.github.io/student-resource-navigator/
- Hub demo URL: https://zaeroni.github.io/student-resource-navigator/student-success-hub/

The demo URLs are served by GitHub Pages from the `main` branch. The site is static (HTML, CSS, JavaScript) with no build step and no backend. It must be served over HTTP because `search.js` loads `data/resources.json` with `fetch`.

## Minimum integration

1. The hub home page links to each component:
   - Student Resource Navigator: `../index.html` (relative link inside this repository)
   - Academic Planner (Team 2): https://ericajcepeda.github.io/cs5391-academic-planner/
   - Student Support Navigator (Team 3): link to be added when their demo URL is available
2. Each component runs on its own and does not depend on the others.
3. The Navigator offers a "Back to Hub" link in its header, pointing to `student-success-hub/index.html`.

## Shared data format

Data file: `data/resources.json`, a JSON array of resource records. IDs are stable and use a category prefix (REG, TECH, GRAD, BILL) with a two digit number, for example `REG-01`.

### Field mapping to the course's recommended Resource format

| Course field   | Our field     | Notes                                               |
|----------------|---------------|-----------------------------------------------------|
| `id`           | `id`          | Same                                                |
| `title`        | `title`       | Same                                                |
| `category`     | `category`    | Registration, Technology, Graduate Support, Billing |
| `description`  | `description` | Same                                                |
| `url`          | `link`        | Official Texas State page                           |
| `tags`         | `tags`        | Array of search keywords                            |
| `lastVerified` | `lastChecked` | Date in `YYYY-MM-DD` format                         |
| (none)         | `summary`     | Extra field, one sentence overview                  |

Other teams can read our records by renaming `link` to `url` and `lastChecked` to `lastVerified`. The extra `summary` field can be ignored.

## Change rules

- IDs do not change once published.
- Any change to field names is documented in a shared issue or reviewed pull request before other teams rely on it.
- Records contain public Texas State links only. No student IDs, grades, or private information.

## Interface agreement

Teams agree on interface names and example data only. No team shares or submits another team's graded code.
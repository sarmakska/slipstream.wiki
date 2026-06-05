# Tabbed dashboard

Available since **v0.7.0**. Five views on one local URL, bound to `127.0.0.1`, fully offline, no CDN. Every byte ships from the local server.

## Live

The view that powered v0.6, kept intact. Six KPI tiles with sparklines (context, optimised, observations, tool calls, files touched, agents). Agents list on the left with task and status. Filterable timeline in the middle, with the kind chip filter (post-tool, pre-tool, plan, etc) on top. Plan, inline-SVG mind map, session work breakdown and per-skill activity panel on the right. Token budget editor inline. Pause / resume the live stream, copy the session id.

## Project

The project-wide overview. Six KPIs at the top:

- sessions recorded
- observations (with the last-activity date)
- unique files touched
- optimisation percentage (with tokens saved)
- durable memories
- drift flags to review (the tile turns red when non-zero)

Then a **365-day GitHub-style activity heatmap**. Each square is one day; intensity follows observation count. Hovering shows the day and count; clicking jumps to the Journal tab focused on that day.

The bottom row is two panels:

- **File leaderboard** with violet-gradient bars, top 20 by touches across the whole project, with the session count and last-touched date per row
- **Observations by kind** as an inline-SVG donut chart with a colour-coded legend and a centre total

A **distilled lessons grid** sits below the row, listing topics that recurred across sessions.

## Journal

A per-day digest. Date navigation at the top (prev / today / next plus a date picker). Six tiles for the chosen day:

- observations on the day
- sessions involved
- files touched
- drift flags (the tile turns red when non-zero)
- distinct tools used
- distinct skills

Two panels under the tiles: top files for the day with a bar chart, and tools used as colour-coded pills. A sessions-on-this-day list sits at the bottom.

## Sessions

A table of every recorded session. Three columns: id, status (active / past), actions. Per-row actions are `open` (switches the Live tab to that session) and `delete`. Delete is destructive and gated behind a confirmation modal; it removes the event log and observation file for the session.

## Memory

Full-project observation search. The search box queries every observation across every session. Filter chips above the input narrow by kind (edit, plan, decision, search, map, error, run). Results show id, kind (colour-coded badge), timestamp, score and summary. Click a hit to expand the full detail.

In v0.7.2, in MCP-only mode the four memory-reading `sp_` tools (`sp_search_memory`, `sp_timeline`, `sp_observations`, `sp_lessons`) call `captureObservations` with `flushOpen: true` against every session before they query, so the dashboard's Memory tab and these tools always see the latest activity even in editors without `stop` hooks.

## Endpoints

The tabbed UI is wired through the existing `/api/*` surface plus these v0.7.0 additions:

| Endpoint | What it returns |
|---|---|
| `/api/project/summary` | Project-wide totals: sessions, observations, files, opt %, memories, drift |
| `/api/project/heatmap?days=N` | One bucket per day for the requested window (default 90) |
| `/api/project/files?limit=N` | Top files with touches, session count, last-touched timestamp |
| `/api/project/lessons` | Distilled lessons across the whole project |
| `/api/project/day?date=YYYY-MM-DD` | Per-day digest powering the Journal tab |
| `DELETE /api/sessions/:id` | Removes a session's event log and observation file |

All bound to `127.0.0.1`. No telemetry. No phone home.

## Related

- [[Live-Agent-Dashboard]] — the SSE event stream the Live tab consumes
- [[Health-Endpoint]] — `/api/health` and the version-aware restart
- [[Observation-Memory]] — the store the Project, Journal and Memory tabs read from
- [[Cross-IDE-Support]] — how the same dashboard runs in Cursor, Windsurf, Antigravity, VS Code and JetBrains

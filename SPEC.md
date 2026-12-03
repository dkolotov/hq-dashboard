# HQ live dashboard for Dmitry's Grok Bots — spec

Build ONE static page (index.html, plain HTML+CSS+JS, no build step, no backend, no tracking) and deploy it to GitHub Pages
(gh is logged in as `dkolotov`; create a new PUBLIC repo `hq-dashboard`, push, enable Pages, return the https URL).
The page contains NO secret. The private channel name is given only in the URL fragment: `https://<page>/#<TOPIC>` (TOPIC looks like `hq-xxxxxxxx`).
Never log, store or send TOPIC anywhere except to https://ntfy.sh/<TOPIC>. If there is no fragment, show a short hint "open the link with #topic".

## Data source
Read `https://ntfy.sh/<TOPIC>/json?poll=1&since=12h` on load (newline-delimited JSON; each event has `message` = a JSON string, ignore events without it
or with malformed JSON), then keep live with EventSource/SSE on `https://ntfy.sh/<TOPIC>/sse` (reconnect on drop; also re-poll since=12h every 5 min as a fallback).
Messages stay 12 hours on ntfy, so always rebuild state from all events ordered by time (latest wins).

## Message formats (value of `message`)
- status:   {"bot":"Name","status":"working|done|idle|waiting_user|error","step":"short task label"}   -> latest per bot; show time since update. If `waiting_user` -> highlight "needs me" with the step text; `error` -> red; `working` -> animated; `done`/`idle` -> calm. Stale >12h = "no data".
- roster:   {"roster":["Bot A","Bot B"]}   -> full list of bots (latest roster wins); bots with no status yet show "no data".
- groups:   {"groups":{"Bot A":"Team name"}}  -> merge; each team = one floor (building cross-section: floors stacked, bots as little characters in rooms). Team order: Ops on top, then the others alphabetically.
- chat:     {"chat":{"Bot A":"grokbot://app/v1/agent?id=..."}} -> merge; clicking a bot opens this link (grokbot:// deep link) in a new tab/location.
- looks:    {"looks":{"Bot A":{"shape":"sphere","color":"#1E86FC","accessory":"none"}}} -> merge. shapes: sphere, cloud, rounded_square, star4, star6, clover, bubble, flower, drop, pill, triangle, pentagon, hexagon, cone, trio; accessories: none, glasses, antenna, stem, bow. Draw each bot as an inline SVG character: that shape in that color, two eyes, accessory on top/face. Unknown values -> sphere/grey/none.
- routines: {"routines":{"bot":"Name","items":[{"name":"...","schedule":"...","next_run":"ISO"}]}} -> per bot, show in a side panel / popover when a bot is clicked (also "next run" relative time).
- usage:    {"type":"usage","total_used_pct":37,"resets_at":"ISO","bots":{"Bot A":4.1}} -> latest wins; top bar with weekly limit progress (green <70, amber 70-90, red >90), reset countdown, and a per-bot share list (sorted desc).
- check:    {"check":{"bots":["Bot A"]}} -> health check started; for 15 minutes after it, show which listed bots have posted a status line since then (✓) and which have not (…).

## UX
Dark, clean, mobile-friendly. Header: title "HQ", counts (working / needs me / error / total), usage bar. A "Needs me" banner at top listing bots with waiting_user and their step.
Floors list below. Auto-refresh without flicker. Russian UI labels are fine (status names: работает, готово, ждёт тебя, ошибка, нет данных) but keep bot names exactly as received. Escape all strings (they are untrusted text; use textContent, never innerHTML with data). Only open `grokbot://` links from the chat map.

## Test
Test with your OWN throwaway topic (e.g. `hq-test-<random>`), publish sample lines of every format with curl, check rendering, then delete nothing of Dmitry's.
Report: final URL, repo URL, and anything that failed. Do not ask questions; decide yourself.

# Xgo Local Log Reader — v100.0

**Suggested price: US$19**

A local-only log reader. Paste a log or upload a log file from **your own system only**, and analyse it entirely in your browser. Nothing is sent anywhere. No network connection. No fetch/XHR. No external resources.

## What it does

- Paste log text, or upload a `.log` / `.txt` / `.csv` / `.json` / `.jsonl` file (read with FileReader, in your browser only)
- Two sample logs included — invented demo data only, TEST-NET and private IP ranges only: the original 15-line log, and a larger 60-line log
- Multi-format detection: plain text, CSV rows, or JSON lines (one JSON object per line — level, message and IP fields are used where present), with a format note shown after every analysis
- Analysis, all local:
  - Total lines, errors, warnings, failed logins, successful logins, suspicious lines
  - Suspicious patterns in plain words (11): failed login, SQL injection pattern, cross-site scripting pattern, repeated 404 / probing, server error (500), login/admin page probing, brute-force burst (5+ failed logins from one IP), directory traversal (`../`), port scan pattern, user-agent probing, rate-limit (429)
  - Severity filter (All / High / Medium / Low) for the pattern table
  - Search box filtering the matching lines (debounced), and a separate IP search
  - Top IP addresses in the log, with TEST-NET / private-range notes — select an IP to see its detail (counts and its lines)
  - Timeline by hour, as a table and as a CSS bar chart (no libraries)
  - Matching lines shown in context
  - Verdict summary: overall risk label (Low / Guarded / Elevated / High) computed from pattern counts, with plain-word reasons and a "what to check next" checklist (demo guidance only, not security advice)
  - Analysis duration display and a session timer (pauses while the tab is hidden)
- Saved analyses in localStorage (local only): list with date, source and line count; load or delete; tick two and compare them side by side. Sample and pasted/uploaded analyses are labelled by source.
- Large-paste guard: pastes over 5,000,000 characters or 200,000 lines are capped with a clear message, and large logs are analysed in chunks so the page does not freeze
- Dark mode toggle (saved locally), print stylesheet, keyboard shortcut (Ctrl/Cmd+Enter to analyse), copy summary to clipboard
- Accessibility: skip link, aria-live results, focus moves to the results heading on analyse, labelled controls, reduced-motion support
- Responsive: cards, grids and tables stay aligned on a 375px phone and on desktop, with horizontal scrolling for wide tables
- Export results as `.txt` or `.csv`, matching lines as `.txt`, patterns as `.csv`, and a full self-contained report as `.html` — all created locally in your browser
- Clear / reset

## Honest limits

- **Local only:** analysis runs in your browser with JavaScript. Nothing leaves your computer.
- **Your logs only:** only ever use logs from a system you own or are authorised to look after, with permission where required. Never anyone else's logs, traffic, or personal information.
- **Demo / training tool only:** not certified, not audited, not a security service, not military-grade, not contract-ready.
- **It does not monitor, scan, block or connect** to any network, device or person. It only reads text you give it.
- A pattern match means the pattern appears in the log — it is not proof of an attack.

## Files

- `index.html` — single-file app, v100.0
- `README.md` — this file

## Testing

- `node --check` on the extracted inline script: passes
- jsdom suite (`/tmp/logreader-v100-test/test.js`, not in the project folder): **91/91 passed, 0 JS errors** — sample A (15 lines: 3 errors, 6 warnings, 4 failed logins, 2 successful logins, verdict Elevated), sample B (60 lines: 7 errors, 38 warnings, 12 failed logins, 5 successful logins, brute-force burst 1, traversal 3, port scan 3, user-agent probing 4, rate-limit 6, verdict High), search/severity/IP filters, IP detail, dark mode persistence, copy summary, Ctrl+Enter, line/character guards (200,000 lines / 5,000,000 characters), JSON-lines and CSV detection, saved analyses load/delete/compare, session timer, all five exports with v100.0 filenames, file upload via FileReader, accessibility markers, print/reduced-motion/responsive CSS, clear/reset, empty analyse, file:// opened-locally note, no fetch/XHR, no external resources

## Version history

- **v100.0 (13 Dec 2026)** — Final polish decade (v91–v100): consistent spacing scale across the page, aligned stats/cards/tables, footer version stamp, "opened locally" note (shows `file://` when opened as a local file), final full test pass (91/91).
- **v91–v100** — Final polish (see v100.0 above).
- **v81–v90** — Second sample log: a larger 60-line demo log (TEST-NET/private IPs only) selectable alongside the original; saved-analysis history labels sample vs pasted/uploaded sources.
- **v71–v80** — Verdict summary: overall risk label (Low / Guarded / Elevated / High) computed from pattern counts, with plain-word reasons and a "what to check next" checklist (demo guidance only, not security advice).
- **v61–v70** — Multi-format log support: detects plain text, CSV rows, and JSON lines (one JSON object per line; level/message/IP fields used where present) and shows a format note.
- **v51–v60** — Export improvements: matching lines as `.txt`, full report as a self-contained `.html` file, patterns as `.csv` (summary `.txt`/`.csv` exports kept).
- **v41–v50** — Peak performance: cached DOM lookups, chunked line processing for large logs, debounced search, DocumentFragment renders, session timer pauses when the tab is hidden.
- **v31–v40** — Accessibility pass: skip link, aria-live results, focus to the results heading on analyse, labelled controls; reduced-motion support; responsive alignment audit (375px phone and desktop, no overflow).
- **v21–v30** — Saved analyses in localStorage (list with date/line count, load/delete, local only), compare two analyses side by side, session timer and analysis duration display.
- **v11–v20** — More patterns: brute-force burst (5+ failed logins from one IP), directory traversal (`../`), port scan pattern, user-agent probing, rate-limit (429), each with plain-word explanations; per-IP detail on click; per-hour CSS bar chart.
- **v2–v10** — Search box filtering matching lines plus IP search; severity filter (All/High/Medium/Low); dark mode toggle (saved locally); copy summary to clipboard; print stylesheet; Ctrl/Cmd+Enter to analyse; line-count / file-size guard with a clear message for very large pastes (analysed in chunks, no freeze).
- **v1.0 (13 Dec 2026)** — First release. Local-only log reader, sample log, exports.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.

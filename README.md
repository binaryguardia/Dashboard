# Integrated QA Dashboard

One professional, self-contained, air-gapped Windows application that runs six
web-application checks behind a single URL, one login and one report:

| Tool | What it does |
| --- | --- |
| **Bandwidth** | Measures real transferred bytes per page, slow responses and oversized images. |
| **Link Audit** | Finds broken, inactive, IP-based and external links, plus visible code-hygiene issues (inline CSS/JS, commented links). |
| **PDF Watermark & Embedded Link Audit** | Finds every published PDF in scope, verifies the required watermark and lists clickable/printed URLs inside the document. |
| **System Audit** | Website-only by default: deep technology inventory, open ports, upload-validation probes and an optional OS activation check over SSH/WinRM. |
| **UI Experience Audit** | One tool, three independent checks: responsiveness at the operator's viewport, click actions on every visible control, and cross-browser rendering in Firefox, Chrome and Edge. |
| **DB Normalization** | Read-only normal-form analysis (1NF/2NF/3NF/BCNF) for MySQL, PostgreSQL, Oracle and Microsoft SQL Server, including keys, functional dependencies and a per-table recommendation plan. |

The dashboard normalises display, findings, metrics, proof files and exports.
It never invents a result: every row comes from a stored run, and every finding
carries its own screenshot where one was captured (or states plainly that none
exists).

## Quick start (packaged Windows)

1. Copy the distribution folder to the Windows 10/11 x64 machine.
2. Double-click `start.bat` (uses the bundled Python, Chromium/Firefox and
   Tesseract; no installs and no internet).
3. The dashboard opens at `http://127.0.0.1:8000/` (development builds may use
   another local port).

Development launch from this folder:

```bat
runtime\python\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8099
```

## Deep crawling and scope

- The shared crawler discovers the whole site frontier (links, JS-rendered
  links, forms, downloads, PDFs) up to the configured page/depth budget. Up to
  20 URLs sharing one pattern are kept, so eight products or six documents are
  not silently cut to three.
- **External and IP-based links are found everywhere they hide**, not just in
  plain anchors: `<iframe>`/`<frame>` `src` and `srcdoc`, media `<video>`/
  `<audio>`/`<source>`/`<track>` `src`/`poster`, `<object>`/`<embed>`,
  form `<button formaction>`/`<input formaction>`, legacy `background`,
  SVG `<use>`/`<image>`/`<feimage>` href/xlink:href, `<blockquote>`/`<q>`/
  `<del>`/`<ins>` cite, `<html> manifest`, meta refresh and `og:image`,
  lazy `data-*` attributes, CSS `url(...)`/`@import`, inline JS assignments,
  `setAttribute`, `fetch`/`axios`/dynamic `import`, and `<script>` blocks.
  External-hostname and IP-based references in any of these are reported as
  `internet` / `ip_based` findings. (The old subresource filter that silently
  dropped external `<link>`/`<script>`/`img`/`source` references was removed.)
- Dynamic sites always run tools one at a time with exactly one active page,
  even when "Run tools at the same time" is ON, so a single-session site never
  sees concurrent tabs.
- UI Experience audits the same deep frontier. When engine discovery returns
  zero pages it falls back to the shared-crawl seeds, so the run still covers
  every page the other tools saw.
- UI Experience opens its own browser after the shared browser has logged out
  and closed. DB Normalization uses no browser at all.

## Slow targets, timeouts and expected completion

A production run must not break or file false failures just because a healthy
target is slow. The dashboard treats "no answer yet" differently from "broken":

- **Link Audit** retries a timeout with escalating budgets — `10s -> 20s ->
  40s` for the default timeout. A link that answers on a longer budget is
  healthy. If every budget expires, the link is recorded as **inconclusive**
  in Results → Diagnostics (with the attempted budgets) and is **never** added
  as a "Broken link" finding.
- **Bandwidth** does not abort measurement when its short `6s` HEAD probe
  times out. It falls through to real browser navigation; if navigation itself
  times out, it retries once with a longer `60s` budget. Only a target that
  fails both attempts is marked **INCONCLUSIVE** and kept out of compliance
  findings and page-error counts.
- The per-page watchdog is generous enough to outlive the first navigation,
  its retry, network-idle wait and compliance probes. A scan therefore
  continues through one slow page instead of failing the whole run.
- **STEP 8 — Start** shows an **Expected completion** estimate before START.
  It uses the selected tools/scope plus stored per-tool durations from earlier
  runs of the same host; a first-time target gets a page-count heuristic. The
  estimate is rounded to minutes or hours ("about 2 hours 15 minutes") and
  updates when the target, tools, page limit, app type or UI checks change.
  It never starts a scan or contacts the target.

## Login and logout recording

For Dynamic (login) targets:

1. Choose **Record login.**, sign in in the visible browser (username,
   password, static captcha and role/select choices are recorded as replayable
   steps), then choose **Save recording**. The window stays open and signed in.
2. In that same window choose **Record logout.**, click the site's real
   **Log out / Sign out** control (icon-only controls and `href`-based logout
   links are recognised), then choose **Save logout**. Only then is the window
   closed.
3. Scans replay the saved login, crawl with one tab, and replay the recorded
   logout at the end. Nothing is logged out automatically after Save login.
4. Starting a scan while a recorder window is open returns HTTP 409. A scan
   never opens a manual login window: without a saved recording it stops as
   `blocked_auth` with a clear message.

Credentials are used in memory for the run only. Recordings store replayable
steps, never passwords, cookies or session state.

## UI Experience Audit

- **Responsiveness** uses the viewport configured in Settings, default
  **1024x768**, plus standard desktop/laptop/phone presets
  (1920x1080, 1280x768, 375x667). The selected viewport is kept first, pairs
  are deduplicated and the set is capped at four so every scan exercises real
  responsive breakpoints without exploding runtime. The width/height can be
  changed for every new validation.
- **Click actions** exercises every visible link, button, control and form
  action in scope. Navigation races (`Execution context was destroyed`) and
  locator timeouts are handled with a short actionability window, a DOM-click
  fallback and per-control isolation, so one bad control cannot abort a page.
  Closed `<details>` content is not treated as visible; its `<summary>` still
  is.
- **Cross-browser** compares Firefox, Chrome and Edge. A missing engine falls
  back to Chromium with a logged reason.
- Findings are deduplicated by kind/label/href: one finding per real defect,
  with occurrence count and affected pages. `not_verified` points are excluded
  from findings but kept in the all-points view.
- The result tab has a dropdown (All points / Responsiveness / Click actions /
  Cross-browser / Deliberately skipped). Every point shows its page, status,
  detail and proof screenshot.
- **Proof toggle** in Settings captures an unmarked screenshot for every
  responsive point (including passes) and for every click page. It is OFF by
  default for speed; findings always get their own annotated evidence.
- **Visible crawling** opens the real browser window for the shared crawl and
  for UI Experience's own browser, so the responsive pass and every click
  action can be watched live. If the machine has no interactive desktop, the
  UI browser retries headless and the run continues.

## System Audit - deep technology inventory

- Uses the offline **enthec/webappanalyzer** fingerprint dataset (the community
  continuation of Wappalyzer), vendored under
  `app/engines/system_audit/audit_backend/data/webappanalyzer.json.gz` with its
  GPL-3.0 licence and attribution. 7,647 technologies and 109 categories are
  available without any network call.
- Evidence includes headers, cookies, rendered HTML, meta tags, script URLs,
  inline scripts, JavaScript globals, DOM selectors, CSS rules, visible text,
  page URL, network requests, `robots.txt` and the TLS certificate issuer.
- Versions are extracted where the fingerprint provides them. Confidence tags
  and `implies` / `requires` / `excludes` rules resolve implied technologies and
  suppress contradictory matches.
- Every detected technology and version is matched against the operator's
  approved list and the offline EOL baseline. Unapproved core-stack rows are
  red; third-party/client-side technologies are yellow; low-confidence hits are
  informational.
- **Open ports** are scanned across all 1-65535 ports by default (profile
  "full", nmap `-p-` when available, otherwise the built-in sweep). Every
  open/reachable port is reported as a finding; filtered (no-answer) ports are
  tracked in stats only and never listed as findings. Faster "common" (~58
  well-known ports) and "custom" (1-1024) profiles are available in Settings
  if you prefer a narrower scan.

## DB Normalization

- Read-only: the engine inspects catalog metadata, keys and sample rows; it
  never writes to the target database.
- Supports MySQL (PyMySQL), PostgreSQL (psycopg2), Oracle (oracledb thin mode)
  and Microsoft SQL Server (pyodbc or pymssql). A missing driver fails the check
  with a clear message instead of silently skipping it.
- DB Normalization is **off by default**. It needs a host and database/service
  name; the password is used for that run only and is never written to SQLite,
  events, reports or logs.
- The result tab shows a normal-form outcome graph (top tables by rows and
  clean/1NF/2NF/3NF/BCNF outcomes) and a full per-table table with keys,
  functional dependencies, findings and recommendation plan.

## Reports

- Export PDF, Word, HTML, Excel, CSV or a ZIP bundle from the same stored run.
- Only tools the operator selected appear, and only report options enabled in
  Settings are included.
- The unified report includes a **Validation coverage - all six tools** table.
  A tool that was not selected is shown as "Not selected - not run" instead of
  disappearing.
- Correct/verified PDFs are deliberately omitted from the PDF report; issues
  and unverified/viewer-only documents are listed, with the viewer text source
  noted. Verified PDFs remain in Results and Excel.
- PDF findings state the actual defect explicitly: **Watermark not found**,
  **Watermark angle incorrect**, **Hyperlink found inside PDF** (plus the other
  watermark checks — format, region, colour, footprint). The issue card, the
  appendix tables (with a dedicated **Finding** column) and the per-document
  check-verdict table all use the same wording in the PDF, Word and HTML
  exports.
- Browser console errors are circled in red on the captured evidence
  screenshot (red pill with a white ring around the failing row), both at
  capture time and in regenerated reports for older scans.
- Link-audit evidence is circled too: external/IP-based link findings show a
  red ellipse around the URL status bubble (capture time), and DevTools
  source-search proofs circle every searched-term highlight in red. Older
  scans without a live mark are annotated at report time (`link_proof_marked`,
  cached as `-circled.png`), so every report circles its proofs — not just
  console errors.
- Report layout is consistent across PDF, Word and HTML: A4 with 18.5 mm
  side margins, 18 mm top and 20 mm bottom; tables share one usable column,
  fixed cell padding and a set gap before/after each table so tables never
  touch each other or hug the heading above; header/footer x positions match
  the page margins.
- The per-document **check-by-check verdict table** in the PDF watermark
  section (Check | Expected | Found | Result, rendered below each document)
  is switchable in **Settings → Report — content options → Report summary
  tables** and is **OFF by default**, so the PDF report stays compact
  (document + Recommendation table only). Turn it ON to include the full
  verdict table for every checked PDF.
- Inactive links are reported as **inactive/empty fragment links (end with
  #)**, separate from broken links, in every export.
- After a completed scan the shared browser session is logged out
  (`_release_and_close` runs the recorded logout for every scan that opened a
  browser, static or dynamic).
- **Stop is forceful but preserves data**: a Stop cancels tools cooperatively
  (8 s grace, each saving partial findings) then forces cancellation after a
  20 s hard limit so a stuck tool cannot keep a run "running" forever. Before
  the run flips to STOPPED, `data/reports/unified_report_<id>.pdf` is built
  from whatever is persisted, and `/api/runs/{id}/progress` reports
  `partial_report: true` with the file name so the UI can offer the partial
  report immediately.
- **Activity Trends** are included only when the Settings toggle is ON
  (`sec_trends`, default OFF). The PDF, Word and HTML reports print the same
  locally rendered graph plus a latest-runs table. The report range is
  configurable in Settings and defaults to **7 days**; dates are IST. Days
  without a stored run are shown as zero and no point is invented.
- All human-facing timestamps are IST with an explicit `+05:30` offset.

## Trends and report graph

- The Trends tab and the exported graph read only stored runs from the local
  dashboard database.
- **Settings → Report — content options → Activity Trends** has one toggle and
  a numeric **report range** (default `7`, allowed `1`–`3650` days). The range
  applies to the graph and table in every new PDF, Word and HTML export.
- The graph plots measured responses and findings as bars and scans as a line
  on a second axis. It is rendered offline with Pillow, so no browser,
  JavaScript, CDN or extra package is needed.
- An empty range prints an honest "No stored runs in the last N days" message
  instead of an empty chart. Switching the toggle OFF omits the whole section.
- The latest 30 stored runs are listed below the graph; the full history stays
  in the Trends tab.

## Air-gapped operation

- No CDN, webfonts, analytics or external calls at runtime.
- Local CSS/JS, system fonts and vanilla canvas charts in the dashboard;
  exported trend graphs are rendered offline as PNG with Pillow.
- Bundled Python runtime, Playwright browser builds and Tesseract live beside
  the application. The technology dataset is vendored offline.
- All data stays in the local dashboard database and run folders.

## Dependencies

`requirements.txt` is the single pinned lock for Windows x64 / CPython 3.12.10.
It includes the six database packages used by DB Normalization (SQLAlchemy,
PyMySQL, psycopg2-binary, oracledb, pyodbc, pymssql). Pillow, already pinned
for screenshot handling, also renders the static Activity Trends report graph,
so no charting package (matplotlib, cairo, etc.) is added. Build the offline
wheelhouse on an internet-connected Windows PC, then install on the air-gapped
target:

```bat
py -3.12 -m pip download -r requirements.txt -d wheels --only-binary=:all: ^
  --platform win_amd64 --python-version 3.12 --implementation cp --abi cp312
py -3.12 -m pip install --no-index --find-links wheels -r requirements.txt
```

`pyodbc` also needs the Microsoft ODBC Driver for SQL Server installed on
Windows. Non-PyPI files (Python embeddable runtime, Playwright browsers,
Tesseract, VC++ runtime) are listed in `DOWNLOAD-LIST.md`.

## Tests

Run the regression suite from this folder with the bundled runtime:

```bat
runtime\python\python.exe tests\test_phases.py
runtime\python\python.exe tests\test_link_proofs.py
runtime\python\python.exe tests\test_session_release.py
runtime\python\python.exe tests\test_logout_sanitize.py
runtime\python\python.exe tests\test_pdf_coverage.py
runtime\python\python.exe tests\test_recorder_single_tab.py
runtime\python\python.exe tests\test_linkcheck_fp.py
runtime\python\python.exe tests\test_filetype_fp.py
runtime\python\python.exe tests\test_csrf_replay.py
runtime\python\python.exe tests\test_slow_download.py
runtime\python\python.exe tests\test_inscan_resume.py
runtime\python\python.exe tests\test_trend_chart.py
runtime\python\python.exe tests\test_timeout_hardening.py
runtime\python\python.exe tests\test_eta.py
runtime\python\python.exe tests\test_pdf_status.py
runtime\python\python.exe tests\test_external_discovery.py
runtime\python\python.exe tests\test_ui_viewports.py
runtime\python\python.exe tests\test_report_spacing.py
runtime\python\python.exe tests\test_stop_partial.py
```

`tests/verify_link_scan.py` and `tests/verify_stop_e2e.py` are live-server end-to-end
checks (start `tests/deep_fixture.py 8897` and the dashboard on `:8099` first):

```bat
runtime\python\python.exe tests\verify_link_scan.py
runtime\python\python.exe tests\verify_stop_e2e.py
```

`tests/deep_fixture.py 8897` serves a 36-page fixture with links (including
inactive `#` fragments), forms, PDFs (watermarked, clean and hyperlink
carrying), a viewer-only PDF, popups and a login page for end-to-end
deep-crawl scans. The `/assets` page additionally hides external and IP-based
targets in iframes, media, SVG, lazy `data-*`, CSS, meta images and inline
JavaScript — the link audit must surface all of them.

## Layout

```
integration-f/
  app/            FastAPI server, orchestration, adapters, reporting
  app/engines/    vendored engines (bw_backend, vivek_backend, pdf_backend,
                  rc_engine, db_engine, audit_backend)
  frontend/       offline dashboard (no CDN)
  requirements.txt  ONE pinned dependency set
  scripts/        health_check.py, verify_installation.py
  tests/          regression suite + deep fixture
  runtime/        python + ms-playwright + tesseract (staged at packaging)
  data/           sqlite db, runs, reports, screenshots, downloads, recordings
  start.bat stop.bat health-check.bat verify-installation.bat
```

## Docs

- `FEATURE-INTEGRATION-MATRIX.md` - every original feature and where it lives now.
- `WAVE9-TODO.md` / `PROGRESS-BOARD.md` - integration status and verification evidence.
- `docs/*.orig.*` - original requirements/README snapshots for reference.

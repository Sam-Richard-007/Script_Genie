# ScriptGenie AI — End-to-End Walkthrough

> A guided tour of every feature. Paste this into Microsoft Word (it imports cleanly from
> Markdown via **File → Open → walkthrough.md**, or via Pandoc:
> `pandoc WALKTHROUGH.md -o ScriptGenie-AI-Walkthrough.docx`).
>
> Each `[SCREENSHOT: ...]` placeholder is where to drop an image. Capture the suggested
> screen, then in Word replace the placeholder text with the image (`Insert → Pictures`).

**Plugin version:** 1.0.0
**Author:** Sam Richard — [github.com/Sam-Richard-007](https://github.com/Sam-Richard-007)
**Repository:** [github.com/Sam-Richard-007/Smart-GenAI-Powered-JMeter](https://github.com/Sam-Richard-007/Smart-GenAI-Powered-JMeter)

---

## Table of Contents

1. [Installation](#1-installation)
2. [First-time setup — AI Provider](#2-first-time-setup--ai-provider)
3. [Anatomy of the Listener](#3-anatomy-of-the-listener)
4. [Workflow A — Auto-Correlate with Priorities](#4-workflow-a--auto-correlate-with-priorities)
5. [Workflow B — Manual Smart Extract](#5-workflow-b--manual-smart-extract)
6. [Workflow C — Multi-Group Regex (AI)](#6-workflow-c--multi-group-regex-ai)
7. [Workflow D — Bulk Per-Sampler Assertions via AI Chat](#7-workflow-d--bulk-per-sampler-assertions-via-ai-chat)
8. [Workflow E — Fix Errors (AI) for HTTP + JSR223/BeanShell](#8-workflow-e--fix-errors-ai-for-http--jsr223beanshell)
9. [Workflow F — Recorded Reference baseline](#9-workflow-f--recorded-reference-baseline)
10. [Pop-out Chat & Productivity Tips](#10-pop-out-chat--productivity-tips)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Installation

**Requirements**
- Apache JMeter 5.6.3 or later
- Java 17 or later
- An API key from Groq (free) / Google Gemini (free) / Anthropic Claude / Meta Llama

**Steps**
1. Download `genai-jmeter-plugin-1.0.0-jmeter.jar` from the project's Releases.
2. Copy it to `<JMETER_HOME>/lib/ext/`.
3. Restart JMeter.

> `[SCREENSHOT 1]` — File Explorer view of `<JMETER_HOME>/lib/ext/` showing the
> `genai-jmeter-plugin-1.0.0-jmeter.jar` file. Caption: *"Drop the fat JAR into JMeter's lib/ext folder."*

After restart, the **Tools** menu contains a new entry: **ScriptGenie AI - Plugin**.

> `[SCREENSHOT 2]` — JMeter menubar with `Tools` open, showing **ScriptGenie AI - Plugin** highlighted.
> Caption: *"Tools menu after installation. The keyboard shortcut is Ctrl+Shift+G."*

---

## 2. First-time setup — AI Provider

1. **Tools → ScriptGenie AI - Plugin** opens the main window.
2. The window has two tabs: *HAR → JMX Converter* (deprecated) and *How to Use*.
   Click the **⚙ AI Settings** button in the toolbar.

> `[SCREENSHOT 3]` — Main plugin window with the AI Settings button highlighted.
> Caption: *"The main window — click ⚙ AI Settings to configure your provider."*

3. The AI Settings dialog shows every supported provider:
   - **Groq** (recommended free tier; default model `llama-3.3-70b-versatile`)
   - **Gemini** (free tier; default `gemini-2.5-flash`)
   - **Claude (Anthropic)** (paid; default `claude-sonnet-4-6`)
   - **Meta Llama** (paid; official api.llama.com or Together AI)

> `[SCREENSHOT 4]` — AI Settings dialog with all 4 provider sections visible, Groq API key field highlighted.
> Caption: *"All four providers configurable in one place."*

4. Paste your API key into the relevant provider's field.
5. Pick a model from the dropdown.
6. Click **Test Active Provider** — a "Reply with exactly: OK" round-trip confirms the key works.

> `[SCREENSHOT 5]` — AI Settings dialog after a successful test, with a green check or the response text shown.
> Caption: *"Test Active Provider verifies your credentials before you start using the plugin."*

7. Close the dialog. The plugin remembers your settings until JMeter restarts.

> **Tip:** Groq's free tier is generous and very fast — it's the easiest first provider.
> For richer reasoning (auto-correlate of complex flows), try Claude Sonnet 4.6 or Gemini 2.5 Pro.

---

## 3. Anatomy of the Listener

1. Open or create your JMX in JMeter.
2. Right-click your **Thread Group** → `Add → Listeners → ScriptGenie AI Listener`.

> `[SCREENSHOT 6]` — JMeter's Add → Listeners submenu with **ScriptGenie AI Listener** highlighted.
> Caption: *"Adding the listener — it appears like any standard JMeter listener."*

3. The listener panel has these regions:

```
┌─ Toolbar ───────────────────────────────────────────────────────────────────────┐
│ ◀ AI Chat │ ↗ Pop out │ ⚡ Auto-Correlate │ 🔧 Fix Errors │ 🗑 Clear │ ⋮ Recorded Ref │
└─────────────────────────────────────────────────────────────────────────────────┘
┌─ Left: AI Chat ──┬─ Captured Results table ──┬─ Sampler Result | Request | Response Data ─┐
│   (collapsible)  │                            │                                            │
│   • +Response    │ # | Sampler | Status | ms │  [Tabs]                                    │
│   • 📦 Attach All│                            │  Body — Extract / Multi-Group / Send to AI │
│   • Timer        │                            │  🔍 Find (Ctrl+F)                          │
│   • Assert each  │                            │                                            │
│   • Clear        │                            │                                            │
│   [chat history] │                            │                                            │
│   [input box]    │                            │                                            │
│   [Send] button  │                            │                                            │
└──────────────────┴────────────────────────────┴────────────────────────────────────────────┘
ScriptGenie AI Listener — live AI-assisted correlation              Created by Sam Richard
```

> `[SCREENSHOT 7]` — The full listener at first paint, before any test run. All three columns visible.
> Caption: *"The listener's three-column layout: AI Chat sidebar | Captured Results | Response Viewer."*

4. Run your test (`Ctrl+R`). Each completed sampler appears as a row in the Captured Results table.

> `[SCREENSHOT 8]` — Listener mid-run with several rows captured, status-coloured (green for 2xx, red for failures).
> Caption: *"Every completed sampler appears here. Hover any row for the full sampler name as a tooltip."*

5. Click any row to inspect its request and response. The right pane shows three tabs:
   - **Sampler Result** — summary text (status, time, size, applied hints)
   - **Request** — headers + body
   - **Response Data** — headers + body with the smart-extract toolbar at the bottom

> `[SCREENSHOT 9]` — Response Data tab showing an HTML response, with the bottom toolbar
> (Extract Selection | Multi-Group AI | Send to AI | Find) visible.
> Caption: *"The Response Data tab — select any text to enable extract buttons."*

---

## 4. Workflow A — Auto-Correlate with Priorities

Best when starting from a freshly-recorded JMX where you don't know yet what needs correlation.

1. Run the test once to capture all responses.
2. Click **⚡ Auto-Correlate (AI)** in the toolbar.

> `[SCREENSHOT 10]` — Status bar showing *"Running AI auto-correlation..."* while the AI works.
> Caption: *"AI scans every response and every following request to find correlation candidates."*

3. When complete, the **Proposal Preview Dialog** opens listing every suggestion with:
   - **Apply** checkbox
   - **!** column (⚠ = duplicate already in tree)
   - **Priority** column, colour-coded:
     - **ESSENTIAL** (red) — script will break without this
     - **IMPORTANT** (amber) — needed for realistic flows (order IDs, generated entities)
     - **HANDY** (blue) — nice for reuse (dropdown values, listing IDs)
   - **Type** — Regex / JSONPath / Boundary
   - **Sampler** — exact sampler the extractor goes under
   - **Variable** — editable refName
   - **Detail** — expression preview

> `[SCREENSHOT 11]` — Proposal Preview dialog showing 8–12 rows of varying priorities, with several
> ESSENTIAL (red) rows for csrf_token / authenticity_token / access_token and an amber IMPORTANT
> row for an order_id. Caption: *"Every suggestion is reviewable with priority labels. ESSENTIAL/IMPORTANT pre-ticked; HANDY left for you to opt in."*

4. Click any row to see full reasoning in the bottom details pane.
5. Edit variable names if you want shorter names — duplicates are re-checked as you type.
6. Untick anything you don't want.
7. Click **✓ Apply Selected to JMX**.

> `[SCREENSHOT 12]` — The JMeter tree showing the new Regex Extractor / JSONPath Extractor /
> Boundary Extractor elements added under the matching samplers.
> Caption: *"After Apply, the extractors appear directly under each sampler in your loaded JMX. Press Ctrl+S to save."*

> **Re-runs are safe:** click Auto-Correlate again later and previously-added extractors are
> flagged amber as duplicates and deselected by default — no more accidental duplicates.

---

## 5. Workflow B — Manual Smart Extract

Best when you spot a value yourself and want fine control over the boundaries.

1. Click a captured row → switch to **Response Data** tab.
2. Highlight the value you want to extract.

> `[SCREENSHOT 13]` — Response Data tab with a CSRF token text highlighted in the body.
> Caption: *"Select the dynamic value with your mouse."*

3. Click **Extract Selection** (or right-click → **Extract Selection (Smart)**).
4. The **Smart Extractor Dialog** opens with separate fields:
   - **Variable Name** — auto-suggested from the selection (editable)
   - **Extractor Type** — Regex / JSONPath / Boundary
   - **Left Boundary** — auto-detected from response context, editable
   - **Value** — the text you selected
   - **Right Boundary** — auto-detected, editable

> `[SCREENSHOT 14]` — Smart Extractor dialog with all three boundary fields populated.
> Caption: *"L / Value / R fields make boundary correction trivial."*

5. Click **🤖 AI Suggest** to have AI propose smarter boundaries by reading the full response.
6. Click **Test Expression** to see exactly what the regex would capture against the live response.
7. If everything looks right, click **Apply Extractor**.
   - If a same-named extractor exists, you get a duplicate-warning prompt first.
8. The extractor is added live to the matching sampler in your JMX tree.

> `[SCREENSHOT 15]` — Status bar after applying with "Manual extractor added for: <value>".
> Caption: *"Confirmation in the status bar. The new extractor is now in the tree."*

---

## 6. Workflow C — Multi-Group Regex (AI)

Best when a table or repeated structure contains many values you want at once.

**Example:** an Appointment History page with rows containing `<td>Doctor</td>`, `<td>Speciality</td>`,
`<td>Fee</td>`, etc., and an `appointment-history.php?id=...` link per row.

1. Open the relevant captured row, switch to **Response Data**.
2. Highlight **one representative row** (not the whole table — AI uses the full body for anchoring,
   and only needs one row to know the pattern).

> `[SCREENSHOT 16]` — Response Data tab with one full `<tr>...</tr>` block highlighted.
> Caption: *"Highlight one representative row — AI will read the surrounding markup to build a pattern that matches all rows."*

3. Click **🪄 Multi-Group (AI)**.
4. AI generates a **single Regex Extractor** with:
   - A single-line regex containing **multiple `(.*?)` capture groups**
   - **Match Number: -1** (capture every match in the response)
   - A meaningful `refName` like `C_AppHistory`

> `[SCREENSHOT 17]` — Proposal Preview dialog with one ADD_REGEX row showing the multi-group
> regex in the Detail column. Caption: *"One extractor — every value across every row is captured."*

5. Apply. After the next run, every value is available as a JMeter variable:
   - `${C_AppHistory_1_g1}` — group 1 of row 1
   - `${C_AppHistory_1_g4}` — group 4 of row 1 (e.g. the fee)
   - `${C_AppHistory_2_g4}` — group 4 of row 2
   - `${C_AppHistory_matchNr}` — total number of rows matched

> `[SCREENSHOT 18]` — The applied Regex Extractor element in JMeter's tree, with its config pane
> showing the multi-group regex, match number -1, and reference name. Caption: *"A single Regex Extractor element does the work of many."*

6. Use the captured groups from anywhere — JSR223 PostProcessor example:
```groovy
int n = (vars.get("C_AppHistory_matchNr") ?: "0") as int
for (int i = 1; i <= n; i++) {
    int fee     = Integer.parseInt(vars.get("C_AppHistory_${i}_g4"))
    String apptId   = vars.get("C_AppHistory_${i}_g8")
    String doctor   = vars.get("C_AppHistory_${i}_g2")
    String spec     = vars.get("C_AppHistory_${i}_g3")
    // ... write to file, assert, whatever
}
```

---

## 7. Workflow D — Bulk Per-Sampler Assertions via AI Chat

Best when you want a unique success assertion on every sampler, derived from each one's actual response.

1. Open the AI Chat sidebar (toolbar **◀ AI Chat** if collapsed).
2. Click **📦 Attach All** to attach every captured response to the next message.

> `[SCREENSHOT 19]` — Chat sidebar after Attach All, showing the system message
> "📎 Attached N responses (M chars total)". Caption: *"All responses are now visible to the AI."*

3. Type a request and press **Enter** (use **Shift+Enter** for newlines):
   > *Look at every sampler's response and add a Response Assertion containing the most unique
   > success text per sampler — login should match the welcome text, booking should match the
   > confirmation text, etc.*
4. AI iterates each sampler's response, picks a stable phrase per sampler, and emits **one
   Response Assertion action per sampler**.

> `[SCREENSHOT 20]` — Proposal Preview dialog showing N rows, one Response Assertion per sampler,
> each with a different `assertionContains` text. Caption: *"One assertion per sampler — each derived from that sampler's actual response, not its name."*

5. Apply. Every sampler now has a Response Assertion tailored to its actual response content.

> **Preset shortcut:** Click the **Assert each** quick-action button — it fires exactly this prompt.

---

## 8. Workflow E — Fix Errors (AI) for HTTP + JSR223/BeanShell

Best when a run produced failures and you want AI to diagnose and propose fixes.

1. Run your test. Failures appear red in the table.
2. Click **🔧 Fix Errors (AI)** in the toolbar.

> `[SCREENSHOT 21]` — Toolbar with the Fix Errors button highlighted, and at least one red
> (4xx/5xx) row in the Captured Results table. Caption: *"Click Fix Errors after a run with failures."*

3. The Script Fixer:
   - Collects every failed sample's request, response, headers, and the previous successful sampler's response
   - **Detects JSR223 / Groovy / BeanShell script errors** by scanning response bodies and assertion-failure messages for known stack-trace patterns (`ScriptException`, `MissingPropertyException`, `bsh.EvalError`, etc.)
   - **Tails the last 120 lines of `jmeter.log`** (from working dir / `user.dir` / `JMETER_HOME/bin`) for additional context
   - Sends everything to AI with a fix-pattern playbook (401 → auth header; 400 → correlate stale param; 404 → fix path; JSR223 error → propose corrected script in the right language)

> `[SCREENSHOT 22]` — Proposal Preview dialog from Script Fixer showing 2–3 actions:
> e.g. "add_regex: extract csrf_token from /login response" + "add_jsr223_post: corrected script for the failing PostProcessor".
> Caption: *"Fixes proposed per failure with clear reasoning. JSR223/BeanShell script errors come with corrected scripts."*

4. Review reasoning, untick anything you don't want, Apply.

---

## 9. Workflow F — Recorded Reference baseline

Best when you want AI to compare original recorded values vs current run.

1. Click **⋮ Recorded Ref** in the toolbar → **Load Recorded JMX or HAR...**.
2. Select either:
   - A `.jmx` from JMeter's Test Script Recorder (provides original request data)
   - A `.har` file (provides original request *and* response data)

> `[SCREENSHOT 23]` — File chooser open showing `.jmx` and `.har` files.
> Caption: *"Load whatever you have — recorder JMX or HAR export."*

3. The toolbar button shows the loaded count: e.g. **⋮ Ref: 28 samples**.
4. From now on, every AI call (chat, auto-correlate, multi-group, fix errors) **also sees the baseline**.
5. Ask things like:
   > *Compare the recorded login response to the current run and tell me which token has changed format.*

> `[SCREENSHOT 24]` — Listener toolbar after a baseline is loaded, with the button text showing
> the loaded sample count.  Caption: *"Once loaded, the baseline travels with every AI call."*

---

## 10. Pop-out Chat & Productivity Tips

### Pop out the chat into its own window
- Click **↗ Pop out** in the listener toolbar.
- A separate window (with **minimize / maximize / close** OS buttons) hosts the AI Chat.
- The window stays on top by default — handy on multi-monitor setups.
- Click **↙ Dock** (or close the popup window) to put it back in the sidebar.

> `[SCREENSHOT 25]` — Popped-out ScriptGenie AI Chat window next to JMeter, showing the
> minimize/maximize/close buttons on its title bar. Caption: *"Detached chat — minimize it when you don't need it, dock it back when you do."*

### Search inside a large response
- In the **Response Data** tab, press **Ctrl+F**.
- A find bar appears: type to incrementally highlight every match yellow, with the current match orange.
- `Enter` / `Shift+Enter` step forward / back.  `Esc` closes the bar.

> `[SCREENSHOT 26]` — Response Data tab with the find bar open, several yellow highlights
> and one orange "current" highlight. Caption: *"Ctrl+F gives you a focused search inside big responses."*

### Resize / read full sampler names
- The Sampler column is **resizable** — drag its right edge wider.
- A **horizontal scrollbar** appears if the column is wider than the visible area.
- **Hover any cell** to see the full content as a tooltip.

### Chat input
- **Enter** sends.
- **Shift+Enter** inserts a newline.

---

## 11. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Plugin doesn't appear in Tools menu | Wrong JAR copied (thin instead of fat) | Use `genai-jmeter-plugin-1.0.0-jmeter.jar` (~4.7 MB), not the small one. Restart JMeter. |
| "No AI provider configured" | API key not entered or saved | Tools → ScriptGenie AI - Plugin → ⚙ AI Settings, paste key, **Test Active Provider**. |
| Gemini returns 400 | Old `gemini-1.5-*` model still in use | Pick `gemini-2.5-flash` or `gemini-2.5-pro`. |
| Auto-Correlate returns 0 candidates | Test didn't capture enough responses / no dynamic values present | Run the full flow first. Check the Captured Results table is non-empty. |
| Listener panel grows huge and footer is unreachable | Old build (pre-1.0.0 footer fix) | Reinstall the latest fat JAR. The bottom toolbar now has a guaranteed minimum height. |
| BeanShell PreProcessor uses Groovy | Older AI prompt | Reinstall latest build — language is now forced when "beanshell" appears in your request. |
| JSR223 script error not detected | Error message doesn't match known patterns | Open Fix Errors anyway — the AI also reads the response body which may contain the trace. |
| Pop-out window has no minimize button | Old build (was JDialog) | Reinstall latest build — pop-out is now a JFrame with full OS window controls. |

---

## Closing notes

ScriptGenie AI is under active development. If you find a missing case (e.g. an AI provider
that's not represented, a UI niggle, a script-error pattern that isn't detected), open an
issue or pull request at the repository.

Built by **Sam Richard** — [github.com/Sam-Richard-007](https://github.com/Sam-Richard-007)

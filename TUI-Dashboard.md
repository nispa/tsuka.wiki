🇬🇧 English · [🇮🇹 Italiano](Dashboard-TUI)

<sub>Generated from [`README.md`](https://github.com/nispa/tsuka/blob/main/README.md) — edit that file in the repository, not this page.</sub>

---

## 🖥️ Interactive Terminal UI (TUI Dashboard)

In addition to standard CLI REPL mode, TSUKA provides a rich, full-screen interactive terminal dashboard:

```bash
npm run tui
# or with global binary:
tsuka --tui
```

### ✨ Key Dashboard Capabilities:
* **Zero-Flicker Double-Buffering**: Differential line rendering with 0ms visual latency, ANSI-safe box drawing, and terminal boundary wrapping protection.
* **Real-Time Inference Telemetry (`InferenceTelemetryWidget`)**: Eliminates "blind waiting" during local inference by tracking:
  * `⚡ PREFILL`: KV Cache prompt ingestion; the token count is marked as an estimate (`~N tok est.`) until the backend reports the exact prompt size.
  * `🌊 DECODE`: generation speed measured over the decode window only (prefill excluded) and **TTFT** (*Time to First Token*) in milliseconds.
  * `📊 Latent State & Logits`: confidence meter `[████████░░] 94%` and top candidates — shown **only** when the backend actually returns logprobs.
* **Workspace File Explorer & Code Preview Modal**:
  * Real-time file tree with file-type icons (`📁`, `🟦 TS`, `🟨 JS`, `⚙️ JSON`, `📝 MD`, `🧪 Test`, `🔒 Secrets`).
  * Browse the tree with **`→`** to enter a folder and **`←`** (or the `.. (up)` row) to come back out; the panel title shows the current path and the walk can never leave the workspace jail.
  * Press **`Enter`** (or double-click) to open a folder, or to open the **Workspace File Viewer Modal** on a file, with line numbers, smooth scrolling, and clipboard copy.
  * Press **`i`** or **`Space`** to insert the selected path (folder-aware, e.g. `src/tui/app.ts`) directly into the prompt buffer.
* **Multi-line Input Prompt & Paste Preservation**:
  * **`Shift+Enter`** / **`Ctrl+J`** / **`Alt+Enter`** inserts a newline without prematurely sending.
  * Dynamic elastic input box expanding smoothly from 3 to 6 rows.
  * 2D cursor navigation across lines and seamless multi-line clipboard pasting.
* **Interactive Tools Search & History Filter**:
  * In the **`F2`** Tools tab, type to live-search across all 27 native tools, risk tiers (`SAFE`, `RESTRICTED`, `DANGEROUS`), and execution logs.
* **Markdown Session Exporter**:
  * Type `/export` or `/save` to save the active conversation, reasoning blocks, and tool executions to `exports/session-<timestamp>.md`.
* **Configurable Layout Engine (`F7` / `/layout`)**:
  * Switch between presets (*Default Quadrant*, *Wide Chat*, *Right Sidebar*, *Zen Focus Mode*) and 5 curated color themes (*Cyan*, *Neon*, *Amber*, *Matrix*, *Minimal*).
* **Full REPL Slash Command Parity in TUI**:
  * `/goal <objective>`: Runs dynamic multi-agent orchestrator workflows directly in chat.
  * `/team <team> "<task>"`: Runs multi-agent team collaborative pipelines.
  * `/call @agent1 @agent2 "<topic>"`: Multi-agent round-table debate conferences.
  * `/runs` & `/blackboard`: Inspects recent workflow logs, performance metrics, and session blackboard notes.
  * `/provider`, `/models`, `/benchmark`: Live LLM server switcher, model selector, and capability fingerprinting benchmark suite.
  * `/copy`: Copies last assistant response directly to system clipboard.
* **SGR 1006 Mouse Tracking**:
  * Scroll with mouse wheel across Chat, Files Explorer, and Tools.
  * Click on tabs (`Chat` / `Tools`), click on files to insert file names, click inside the prompt to focus.
* **Interactive Lifecycle Dialogue Modals**:
  * **Timeout Renewal**: When reasoning takes long (e.g. 2 min), prompts to extend (+2m, unlimited, abort).
  * **Tool Round Extension**: When maximum consecutive tool executions are reached, prompts to extend (+15 rounds, conclude, abort).
* **Dynamic Context Window Calibration**: Automatically detects backend context limits via `detectContextWindow` on startup and on model change (`F6` / `/models`).
* **Measured Inference Telemetry**: TTFT, decode speed (prefill excluded from the window) and prompt ingestion rate are measured inside the streaming loop — never synthesized. Token confidence and top candidates are shown only when the backend actually returns logprobs (`"inferenceLogprobs": true` in `tsuka.config.json`, off by default); a backend rejecting the parameter is logged and retried without it.
* **Function Keys & Help Cheatsheet**:
  * `F1`: Chat View · `F2`: Tools View · `F3`: Agent Picker · `F4`: Team Picker · `F5`: Memory Inspector · `F6`: Model Switcher · `F12`: REPL Help Cheatsheet.
  * `?` opens the cheatsheet only when the prompt is not focused, so a question mark stays typable in your message.

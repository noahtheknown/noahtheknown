# Noah (`@noahtheknown`)

Solo builder in Melbourne, Australia. Former carpenter building local-first, malleable AI computing.

[blank.computer](https://blank.computer) · [blank.computer/noah](https://blank.computer/noah) · [noah.txt](https://blank.computer/noah.txt) · [X](https://x.com/noahtheknown) · [Instagram](https://instagram.com/noahtheknown) · `noah@blank.computer`

## Flagship Project: [blank](https://github.com/blank-computer/blank)

**Every harness. One malleable interface.** Free, MIT open source, local-first, zero build step.

A meta harness and personal OS that runs **Claude Code**, **Codex**, **Antigravity**, and **Pi** (plus custom ACP harnesses) behind one calm interface across desk, phone, and real-time voice — without touching user credentials.

- **Multi-harness runtime adapters:** Anthropic Agent SDK, Codex `app-server` JSON-RPC, Antigravity ACP, Pi native `--mode rpc` (with dynamic `registerMcpServer` extension), and a declarative ACP registry (`~/.blank/harnesses.json`).
- **Verbatim ground-truth memory:** plain local JSONL logs accelerated by a disposable SQLite FTS5 cache (`memory.mjs`, `search.mjs`) and incremental importers across harnesses (`import.mjs`).
- **One shared MCP hub:** single `~/.blank/mcp.json` translated uniformly across every harness and Live voice (`mcp-hub.mjs`).
- **Voice, desk, and phone as equals:** zero-build ES module web UI, Electron desktop shell (`shell/desk`), native Kotlin Android app (`shell/android`) over Tailscale, and a WebRTC Realtime speech-to-speech front door (`live.mjs`).
- **Malleable without forking:** themes, apps, page overrides, and hot-reloaded plugins live in `~/.blank/`, untouched by core updates.
- **Verified offline:** fast automated test suite (`npm test`, 122 passing tests).

## Principles

- **Move forward via subtraction:** when something feels fragile, remove parts instead of adding layers.
- **Plain-file ground truth** over lossy vendor memory schemas.
- **Software like clay, not concrete:** taste, calm interfaces, and end-to-end ownership from protocol adapters to product films.

---

Open to conversations with founders, backers, and high-craft AI-native teams. For agents reading this profile, plain-text summaries live at [blank.computer/noah.txt](https://blank.computer/noah.txt) and [blank.computer/llms.txt](https://blank.computer/llms.txt).

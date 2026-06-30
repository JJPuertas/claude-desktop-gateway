# Claude Desktop Shim — Feasibility Investigation

> Goal: run **Claude Desktop** (the official Electron app) against **non-Anthropic / local models**.
> Date: 2026-06-21

## TL;DR

It is **technically possible but high-effort and brittle**, and for almost every real
goal there is a much cheaper path. The reason it's hard is one fact:

> **Claude Desktop does not speak the documented Messages API and has no base-URL knob.**
> It authenticates with **OAuth to your consumer `claude.ai` account** and talks to the
> **private `claude.ai` web backend** — the same undocumented endpoints the web app uses.
> (Confirmed by Anthropic's own Claude Code docs: *"Claude Desktop and cloud sessions use
> OAuth exclusively and do not call apiKeyHelper or read API key environment variables."*)

This is the opposite of **Claude Code** (the CLI), which speaks the public Anthropic
Messages API and respects `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN`. Pointing Claude
Code at any model is a one-liner with LiteLLM/OpenRouter. **None of that applies to the
Desktop app** — there is no env var or config to redirect it.

So a Desktop "shim" can't just swap a base URL. It has to **impersonate the claude.ai
backend protocol**, which is private, minified, undocumented, and changes on every
auto-update.

## How Claude Desktop actually works

- **Electron app**: Chromium renderer + Node main process. Official builds are Mac/Windows;
  Linux runs via unofficial repackaging (`aaddrick/claude-desktop-debian`) that unpacks and
  repacks `app.asar`. The app code is shipped as a (minified) `app.asar` archive — trivially
  **unpackable** with the `asar` tool.
- **Auth**: OAuth login to a `claude.ai` Pro/Max account. No API key, no `ANTHROPIC_BASE_URL`.
- **Backend**: the consumer `claude.ai` web API (e.g. `GET /api/organizations`,
  `POST /api/organizations/{org}/chat_conversations`, and the streaming
  `.../chat_conversations/{uuid}/completion` endpoint). Responses are **SSE in claude.ai's
  internal event schema**, which is *similar in spirit* to the public API
  (`message_start` / `content_block_delta` / `message_stop`) but **not identical** and not
  contractually stable.
- **Telemetry / gating**: Statsig feature flags + Sentry. Some features are gated server-side.
- **Network stack**: Chromium's, which honors the **system root store**, so a system-trusted
  MITM cert generally works (no evidence of hard certificate pinning on its own API; HSTS is
  the main wrinkle).

The practical consequence: **the model is not a pluggable component**. There is no seam the
app exposes for swapping inference. Any shim has to fabricate one.

## Shim strategies (most → least effort to fully emulate)

### A. Full backend emulation (repoint or MITM the whole API)
Patch `app.asar`'s hardcoded `https://claude.ai` to `http://localhost:PORT` (or MITM it), and
stand up a local server that emulates **every** endpoint the app touches: account/me, org
listing, conversation CRUD, file upload, MCP routing, statsig stub, and the completion SSE.
- ✅ No Anthropic account needed; fully offline.
- ❌ Largest reverse-engineering surface; breaks whenever the app adds/changes an endpoint.

### B. Selective interception (recommended PoC) ★
Let the app do **real** OAuth + org/conversation setup against the real `claude.ai`, and
**hijack only the `/completion` request**, returning your own model's output re-encoded in
claude.ai's SSE event shape. Implement via either:
- a **preload-script `fetch`/`EventSource` hook** in the renderer (cleanest — intercept at the
  app's own data layer, target the one call), or
- a **MITM proxy** (`mitmproxy`) that rewrites only the completion route.
- ✅ Emulation surface collapses to ~**one endpoint**; everything else stays real and "just works".
- ❌ Still needs a valid `claude.ai` login; your faked turns get persisted to Anthropic's
  servers; SSE schema still must match the renderer's parser; re-patch/re-verify each update.

### C. Renderer monkeypatch (variant of B)
Inject JS that wraps the renderer's network/stream layer and synthesizes the events the UI
consumes. Most robust against *wire* changes, most fragile against *UI/minification* changes.

**On Linux specifically**, you're already repacking `app.asar` to run the app at all, so
adding a patched preload script (strategy B/C) is the natural, lowest-friction insertion point.

## Cost / risk

- **Effort**: days-to-weeks for a working PoC of strategy B; ongoing maintenance forever
  because the target auto-updates and is minified/undocumented.
- **Brittleness**: any Desktop release can change endpoints, the SSE schema, or minified
  symbol names and silently break the shim.
- **Feature loss**: artifacts, MCP-through-Anthropic-infra, and gated features may misbehave
  once the model isn't really Claude.
- **Terms of Service**: this reverse-engineers/circumvents the official client and (for
  strategy B) sends fabricated content through your Anthropic account. That conflicts with
  Anthropic's ToS. Decide deliberately before investing.

## Cheaper paths that probably meet the real goal

| If the real goal is… | Do this instead | Effort |
|---|---|---|
| Any model in a **Claude-Code-style agent** | `ANTHROPIC_BASE_URL` + **LiteLLM**/OpenRouter | minutes |
| A **polished desktop chat UI + MCP**, any model | **Cherry Studio / LibreChat / Jan / Msty / Open WebUI** (multi-provider + MCP natively) | minutes |
| Specifically the **Claude Desktop binary** driving other models | the shim — **strategy B** | days+ |

## Recommendation

Only pursue the shim if the requirement is *specifically* "the Claude Desktop app, but other
models." In that case build **strategy B (selective interception of the `/completion`
endpoint via a preload `fetch` hook on the Linux repack)** as a proof of concept — it is the
minimum-viable seam and isolates almost all the risk to a single endpoint's SSE encoder.
Otherwise, a multi-provider desktop client is the supported, maintenance-free answer.

## Open questions to settle before building
1. Which of the three goals above is the actual target?
2. Must it work **without** a `claude.ai` account (forces strategy A) or is real login OK (allows B)?
3. Which upstream model(s) — local (Ollama/llama.cpp) or hosted (OpenAI/OpenRouter/etc.)?
4. Acceptable to re-patch on every Desktop update, or need an update-resilient (MITM) design?

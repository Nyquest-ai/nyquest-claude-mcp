<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/nyquest-wordmark-dark.svg">
  <img src="assets/brand/nyquest-wordmark-light.svg" alt="Nyquest" width="232" height="56">
</picture>

<br />
<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/eyebrow-dark.svg">
  <img src="assets/brand/eyebrow-light.svg" alt="Claude Code plugin">
</picture>

# Context Manager for Claude Code

### Keep large tool results out of Claude's context

[![Version](https://img.shields.io/badge/version-0.6.0-2349ce?style=flat-square&labelColor=091935)](.claude-plugin/plugin.json)
[![CI](https://github.com/Nyquest-ai/nyquest-claude-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Nyquest-ai/nyquest-claude-mcp/actions/workflows/ci.yml)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-2349ce?style=flat-square&labelColor=091935)](https://code.claude.com/docs/en/plugins)
[![MCP](https://img.shields.io/badge/MCP-server-2349ce?style=flat-square&labelColor=091935)](https://modelcontextprotocol.io)
[![Measured](https://img.shields.io/badge/cost-%E2%88%9257%25%20on%20a%2013--turn%20session-2349ce?style=flat-square&labelColor=091935)](#what-it-does)
[![License](https://img.shields.io/badge/License-MIT-2349ce?style=flat-square&labelColor=091935)](LICENSE)
[![Site](https://img.shields.io/badge/nyquest.ai-live-2349ce?style=flat-square&labelColor=091935)](https://nyquest.ai)

**Claude keeps working. The context stops growing.**

[**→ nyquest.ai**](https://nyquest.ai) &nbsp;·&nbsp; [**Install**](#install) &nbsp;·&nbsp; [**How it works**](#what-it-does) &nbsp;·&nbsp; [**Docs**](https://docs.nyquest.ai)

<br />

| **−78%** cache writes | **−52%** final context | **−57%** cost | **Identical** output | **Local** by default |
|:---:|:---:|:---:|:---:|:---:|

</div>

---

Claude Code re-sends the whole conversation on every turn, so a 10,000-token test log is
paid for again on every later turn. This plugin parks results like that on disk, leaves
Claude an exact-line digest (head, every error and warning line, counts, tail), and gives
Claude a `recall` tool to pull back precise slices when it needs them. Nothing is rewritten;
the original is one call away, and it survives context compaction.

Measured, not simulated (Phase 3, 2026-09-13): on a 13-turn session auditing twelve 12–14 KB
logs, the plugin cut cache writes 78%, total context read 40%, final-turn context 52%
(138k → 66k tokens) and cost 57% at list prices, with identical, fully correct output and no
recalls. On five short tasks it saved 35% with 10/10 correctness. The plugin's territory is
tool output between the level threshold and Claude Code's own persist limit
(`bashOutputMaxChars`, 30 KB unless you raised it): below the threshold nothing is parked,
above the limit Claude Code already saves the output to a file itself.

## Install

In Claude Code:

```
/plugin marketplace add Nyquest-ai/nyquest-claude-marketplace
/plugin install nyquest@nyquest
```

Or from a shell: `claude plugin marketplace add Nyquest-ai/nyquest-claude-marketplace` then
`claude plugin install nyquest@nyquest`. Requires Node 18+ on your PATH and Claude Code
2.1.121 or newer (the first release where a PostToolUse hook can replace the output of
every tool, which is how parking works). No account needed for local mode; see Modes
below for full mode.

When the plugin is listed in Anthropic's plugin directory (`/plugin` > Discover),
`/plugin install nyquest@claude-plugins-official` installs it without the marketplace step.

Development: `cd server && npm install && npm run build`, then `claude --plugin-dir /path/to/nyquest-claude-mcp`.
The built `server/dist` is committed so installs need no build step; rebuild before committing.

## What it does

| Piece | Behaviour |
|---|---|
| PostToolUse hook | For Bash, PowerShell, WebFetch, WebSearch, Agent and MCP results over the threshold, park the full text under `~/.nyquest/ctx/<session>/` and replace the result with a digest and a footer naming the id. |
| `recall` tool | `recall(id, lines="a-b")`, `recall(id, grep="regex", context=2)`. Exact text, local, no network. |
| `digest_file` tool | Digest a large file you will not edit; full text parked. |
| `list_parked`, `savings`, `configure` | Inspect the session, see estimated savings, move the slider. |
| Session start | One status line: mode, level, store size. |

Never parked: Read, Edit, Write, Grep, Glob. Read stays exact because Edit depends on it.
Targeted reads through Bash (`grep`, `sed -n`, `head`, `tail`) under 8 KB are never parked
either, and nothing is parked unless it saves at least 300 tokens (see Configure).

## Configure

There is no settings screen. Everything is set from inside a Claude Code session, and every
setting persists in `~/.nyquest/config.json`. The line Nyquest prints at the start of each
session shows the current mode and level.

### Level: how aggressively results are parked

Type `/nyquest:level 0.8`, or just tell Claude "set the Nyquest level to 0.8". Run
`/nyquest:level` with no value to see the current setting. Changes apply from the next tool call.

| Level | Parks results over | Notes |
|---|---|---|
| 0 | never | off |
| 0.3 | ~4,000 tokens | deterministic digests only |
| 0.5 | ~1,500 tokens | default; code listings untouched; prose only above ~3,000 tokens |
| 0.8 | ~750 tokens | code listings parked with a definition index |
| 1.0 | ~500 tokens | everything eligible |

Two guards apply at every level. A park must save at least `minSavingTokens` (default 300,
in `~/.nyquest/config.json`) after paying for the digest, the footer and the parking note,
and the replacement must be under 70% of the original. Targeted reads (`grep`, `sed -n`,
`head`, `tail`, `awk`, `Select-String`, or anything piped through `head`/`tail`) under 8 KB
are never parked: those are the exact lines Claude asked for.

Emergency off switch without uninstalling: set `NYQUEST_COMPRESS=off` in your environment,
or say "turn Nyquest off" (which calls `configure(enabled=false)`).

### API key: turn on full mode

Full mode is free and optional. It adds platform condensation for prose results (web
pages from `digest_url` included), `recall(ask="...")` answers, and account-level savings
totals.

1. Sign in at [app.nyquest.ai](https://app.nyquest.ai) and create an API key. It starts with `nq-v1-`.
2. In a terminal session, run `/plugin configure nyquest` and paste the key into the masked
   field. Claude Code keeps it where it keeps its own login (the macOS Keychain, or its
   protected credentials file elsewhere), not in a settings file, and hands it only to this
   plugin. In VS Code, the gear on the plugin's row in Manage plugins does the same. Claude
   Code may also ask for it when the plugin is first enabled; leaving it empty keeps local mode.
3. Restart Claude Code. The session-start line reads **full mode**.

To leave full mode, clear the key with `/plugin configure nyquest` and restart.

Where `/plugin` is not available, such as the desktop app, either of these works instead:

- from a shell, with Claude Code 2.1.285 or newer: put `{"api_key": "nq-v1-..."}` in a file
  and run `claude plugin configure nyquest@nyquest --values-stdin < that-file` (use the id
  `claude plugin list` shows), then delete the file
- in a session: run `/nyquest:setup nq-v1-...` or say "set my Nyquest API key to nq-v1-…".
  This saves the key in plain text in `~/.nyquest/config.json`, and passes it through the
  chat transcript. Say "remove my Nyquest API key" to delete it again.

A key in the plugin configuration takes precedence over one saved in `config.json`.
`/nyquest:savings` says which one is in effect, never the key itself. The `NYQUEST_API_KEY`
environment variable is no longer read as of 0.6.0; move a key kept there into the plugin
configuration.

### Check the state

`/nyquest:savings` shows mode, level, what has been parked and recalled this session, and in
full mode your account totals. `list_parked` lists the parked results.

In full mode the plugin also reports each park to your account as counts only (tool, content
class, sizes; never the content), so [app.nyquest.ai/savings](https://app.nyquest.ai/savings)
shows what the plugin kept out of Claude's context across all your machines, and the level
slider under Settings → Claude Code plugin stays in step with `/nyquest:level` (last change wins).

### Updates

The session-start line says when a newer version exists, for example
`Nyquest 0.6.0 is available (this session runs 0.4.0): /plugin update nyquest@nyquest, then /reload-plugins`.
The plugin never fetches anything to find out: it compares its own version with the marketplace
catalog Claude Code keeps on disk, and in full mode with the latest version the platform reports
in the settings response it already receives. Claude Code performs the update.

Third-party marketplaces do not auto-update by default. Refresh the catalog with
`/plugin marketplace update nyquest`, or enable auto-update for the nyquest marketplace under
`/plugin` > Marketplaces, and new releases install in the background after each session starts.

## Modes

- **Local** (default, no account): all digests are deterministic and everything stays on
  your machine.
- **Full** (Nyquest API key, free): prose results from web and agent tools (WebFetch,
  WebSearch, Agent) get semantic condensation on the Nyquest platform, `recall(ask="...")`
  answers a question over such a parked output so only the answer enters Claude's context,
  `digest_url` fetches and condenses a page, and `savings` shows your account totals.
  Bash, PowerShell, file and MCP output never leaves the machine unless you opt a tool in
  (`configure(remoteTool="Bash", remoteEnabled=true)`, or `"remoteTools": {"Bash": true}` in
  `~/.nyquest/config.json`). Text is redacted for common secret formats before it leaves the
  machine. Nyquest stores counts only, never content, but the text is processed by the
  third-party model providers the platform routes to; see the
  [privacy policy](https://nyquest.ai/privacy). Per-user cap of 400 platform calls a day;
  local mode keeps working when the cap or network is out.

  Endpoints used: `POST /v1/plugin/condense`, `POST /v1/plugin/ask`, `POST /v1/plugin/events`
  (counts only), `GET`/`PUT /user/plugin/settings` (level sync at session start; the response may
  carry `latest_version` for the update nudge) and `GET /user/plugin/savings`, all on
  `https://api.nyquest.ai` (override with `apiBase` in `~/.nyquest/config.json` or `NYQUEST_API_BASE`).

## Privacy

Parked text lives under `~/.nyquest/ctx` and is purged after 7 days (`retentionDays` in
`~/.nyquest/config.json`). In local mode no content leaves the machine. `~/.nyquest/shapes.json`
records only the field names of tool responses so unknown shapes can be supported.

What leaves the machine, by mode and tool:

| Mode | Tool result | Sent to Nyquest |
|---|---|---|
| Local | any | nothing |
| Full | WebFetch, WebSearch, Agent prose over the prose threshold | the text, secrets redacted, for condensation |
| Full | `recall(ask=...)` on those results, `digest_url` | the text, secrets redacted, for the answer or digest |
| Full | Bash, PowerShell, `digest_file`, MCP tools | nothing, unless the tool is opted in with `remoteTools` |
| Full | every park | counts only: tool name, content class, sizes |

Text sent to the platform is processed by third-party model providers. Nyquest keeps
counts, never content. Policies: [privacy](https://nyquest.ai/privacy), [terms](https://nyquest.ai/terms).

## Support

- Bugs and feature requests: [GitHub Issues](https://github.com/Nyquest-ai/nyquest-claude-mcp/issues).
- Security or privacy concerns, or anything you would rather not post publicly: [nyquest.ai/support](https://nyquest.ai/support).

## Development

```bash
cd server
npm run build          # tsc -> dist/, one readable .js per source file (runs check-version first)
npm test               # node --test: digests, classifier, hook, fake-platform full mode, store races
npm run typecheck
npm run check-version  # server/package.json must equal .claude-plugin/plugin.json
node scripts/validate-corpus.js path/to/corpus.jsonl   # digest ratios and error-line retention
```

CI runs the same steps on Ubuntu and Windows with Node 20 and 22, and fails when the
committed `server/dist` differs from a fresh build, including a file the build adds or
drops. To release: bump the version in `.claude-plugin/plugin.json` and
`server/package.json`, rebuild, commit, run `claude plugin tag --push`, then bump the
entry in the marketplace repo to match. See
[CHANGELOG.md](CHANGELOG.md) for what changed and [docs/REVIEWER-KIT.md](docs/REVIEWER-KIT.md)
for a guided evaluation.

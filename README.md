<h1 align="center">🧭 Plainboard</h1>
<p align="center"><em>Your board is plain text you own.</em></p>

<p align="center">
A file-first, agent-native personal board. No signup. No backend. Works offline.
</p>

---

## What it is

Plainboard is **one plain-text file** (`board.md`) that holds everything you're trying to keep track of — work, personal, health, learning, whatever. That file is the whole product. Everything else is an optional layer on top of it:

| Layer | Setup | Works when |
| --- | --- | --- |
| ✍️ **Edit the `.md` by hand** | none | always — zero prerequisites |
| 🖥️ **The web app** (this repo) | open a URL | offline, on any device |
| 🤖 **MCP server** *(roadmap)* | one-time | any AI assistant reads/writes it for you |
| 🔁 **GitHub sync** *(roadmap)* | connect once | the file lives in your own gist/repo |

The point: **you own the file, and it degrades gracefully.** With no tools at all, it's still a readable, hand-editable Markdown file. With the app, it's a fast board you sort, filter, and jump around. With an AI assistant, you just say *"add renew passport to my board"* and it lands.

## Why it's different

Task apps make you live in their app. Git task tools are dev-only CLIs. Plainboard is the **agent-native** middle: a file you own that any AI you already talk to can operate — with a pretty UI and a hand-edit fallback that needs no setup at all.

## Features (today)

- **Priority · Impact · Effort** on every task, with an automatic **⚡ quick-win** flag
- **Sort** by priority / impact / effort / quick-wins, **group** by section or flat
- **Filter** by domain, status, priority; **live search**; **⌘K jump** palette
- **Notes** (comments) on any task
- **Import / Export** a `board.md` — your data, in your file
- **Offline**, local-first (nothing leaves your browser), light + dark themes

## Quickstart

```bash
# Just open it — no build step.
git clone https://github.com/arjxn-py/plainboard
open plainboard/index.html      # or serve it: npx serve plainboard
```

Or use the hosted copy on GitHub Pages (see the repo's Pages URL). Click **Import** and pick a `board.md` (there's an example in this repo) — or start from the built-in demo and **Export** when you want your own file.

## The `board.md` format

Human-readable Markdown for reading/hand-editing, plus a machine-readable JSON block at the bottom (after a `<!-- plainboard:v1 -->` marker) that the app and future MCP server use. Keep the JSON block when you hand-edit. See [`board.md`](./board.md) for a working example.

Each task: `{ id, section, tag, dom, title, pri (0–3), imp (1–3), eff (1–3), next?, link? }`.

## Roadmap

- **M0 — this repo:** standalone app, add/edit/delete tasks, import/export, GitHub Pages, MIT ✅
- **M1 — GitHub sync:** store `board.md` in your own gist/repo (device-flow or token)
- **M1.5 — Start from GitHub:** paste any username → generate a board from public activity
  (open PRs → *In progress*, review requests → *Now*, assigned issues → *Now*) via the public
  GitHub API. Pure client-side (api.github.com is CORS-enabled), no backend. Optional token for
  private data, notifications, and higher rate limits. Ships as its own PR.
- **M2 — MCP server:** `npx plainboard` so any AI assistant edits your board
- **M3:** BYO-key / local-model capture, installable PWA, offline sync

## License

MIT — see [LICENSE](./LICENSE).

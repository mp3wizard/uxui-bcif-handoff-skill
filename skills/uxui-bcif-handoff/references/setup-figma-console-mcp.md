# Setup — Figma Console MCP (required for annotations)

Loaded in **Phase 0** when the preflight finds the Console bridge missing or disconnected.

## Why this is required

The official Figma MCP server does **not** yet support writing native Dev Mode annotations. Reading tokens/components/screenshots works on Official, but the `logic`-annotation pass (Phase 4) — the core of this skill — can only be done through **Figma Console MCP** (`figma_get_annotation_categories`, `figma_set_annotations`, `figma_get_annotations`). Until Official ships annotation writes, Console MCP is a hard dependency. The audit-only phases (2–3) can run without it, but the hand-off is never GO without annotations, so set this up first.

## What Claude can and cannot do

Claude drives the checks and prepares commands, but two steps are the user's — by security policy and by Figma's design:

- **Personal Access Token (PAT)** — a secret starting `figd_`. Claude must never receive or type it. The user runs the registration command (or `/mcp`) with their own token.
- **Import the Desktop Bridge plugin** — a Figma Desktop GUI action (Plugins → Development → Import from manifest). Only the user can click it.

Everything else — detecting state, generating the exact command, verifying the connection — Claude does.

## Installed as a plugin? MCP is already bundled

This skill ships as a plugin with a bundled `.mcp.json` declaring **both** servers — `figma-console` (stdio via `npx -y @mp3wizard/figma-console-mcp@latest`) and the official `figma` HTTP server. When the plugin is installed (Claude Code **or** Cowork), the client auto-registers both — **no `claude mcp add` needed**. Two things still apply:

- Set the env var **`FIGMA_ACCESS_TOKEN`** (`figd_…`) so the Console server authenticates. In Cowork/Claude Desktop set it in the app's MCP/environment settings; in a shell set `export FIGMA_ACCESS_TOKEN=figd_…` before launch. Claude never handles this value.
- The official `figma` server prompts an **OAuth** sign-in on first use — the user approves it in the client.

So on a plugin install, **skip Step A** below (server registration is automatic) — you still need **Step 0** (Node.js, for the npx-based Console server), **Step B** (import + run the Desktop Bridge plugin in Figma Desktop), and **Step C** (verify). Step A stays for manual (non-plugin) Claude Code setups.

## Preflight (Claude runs this first)

1. Check the MCP server is registered and connected:
   ```bash
   claude mcp list | grep -i figma-console
   ```
   `✔ Connected` → server side is up, skip to the bridge check. Absent, `Needs authentication`, or failed → go to Step A.
2. Check the bridge is live from inside the session: call `figma_get_status`.
   - Responds `Local · ready` (or equivalent) → **setup complete**, return to Phase 1.
   - Tool not available / errors → the plugin isn't running in Figma → go to Step B.

## Step 0 — Node.js (prerequisite for the NPX method)

The server runs with `npx`, which **ships with Node.js**. No Node = no npx = the server cannot start. Check first:

```bash
node --version && npx --version
```

- Both print a version (Node ≥ 18 recommended) → Node is ready, go to Step A.
- `command not found` → Node isn't installed. Installing Node is a **user action** (system-level). Point the user to one of:
  - **nvm** (recommended, no sudo): `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash` → restart shell → `nvm install --lts`
  - **Official installer**: https://nodejs.org (LTS build)
  - **Homebrew** (macOS): `brew install node`
  Then re-run the check above before continuing.

## Step A — Register the MCP server (user action, Claude prepares)

The server runs via NPX; no global install of the server itself. Claude hands the user this command to run in their terminal (the user substitutes their own `figd_` token — do NOT ask them to paste it into chat):

```bash
claude mcp add figma-console \
  -e FIGMA_ACCESS_TOKEN=figd_YOUR_TOKEN_HERE \
  -- npx -y @mp3wizard/figma-console-mcp@latest
```

Notes:
- Create a PAT: Figma → Settings → Security → Personal access tokens (starts `figd_`).
- Alternative: run `/mcp` in an interactive Claude Code session and add it through the UI.
- Keep the command exactly `npx -y @mp3wizard/figma-console-mcp@latest` and pass the token with `-e`. If the plugin is also installed, Claude Code then recognises both entries as the same server and starts it once.
- After adding, the user restarts the session (or reconnects MCP) so the `figma_*` tools load.
- First launch of the server auto-creates the plugin files at `~/.figma-console-mcp/plugin/` — needed for Step B.

## Step B — Install & run the Desktop Bridge plugin (user action)

One-time import, then run-per-file:

1. Open **Figma Desktop** (normal launch) and open the file to audit.
2. **Plugins → Development → Import plugin from manifest…**
3. Select `~/.figma-console-mcp/plugin/manifest.json` (stable path, auto-created by the server).
4. Run it: **Plugins → Development → Figma Desktop Bridge**.
5. The plugin scans ports **9223–9232**, connects to the running MCP server, and shows **`Local · ready`**.

Re-import is only needed after a server update whose release notes call for it — most upgrades stay wire-compatible.

## Step C — Verify (Claude)

Call `figma_get_status`. Green → tell the user setup is done and continue to Phase 1. If it still fails:

1. Wait ~15s — the plugin auto-reconnect probe fires every ~12s and usually recovers.
2. Call `figma_diagnose` / `figma_reconnect`.
3. Confirm the plugin is actually **running** in the open file (the bridge only connects while the plugin window is open).
4. Confirm Figma Desktop (not the browser) is being used — the bridge needs the desktop app.

## Prerequisites summary

| Requirement | How to get it |
|---|---|
| Figma Desktop app | https://www.figma.com/downloads/ |
| Personal Access Token (`figd_`) | Figma → Settings → Security → Personal access tokens |
| Node.js ≥ 18 (gives `npx`) | nvm / nodejs.org / `brew install node` — check `node --version` (Step 0) |
| Console MCP server | `claude mcp add figma-console … npx -y @mp3wizard/figma-console-mcp@latest` |
| Desktop Bridge plugin | Import `~/.figma-console-mcp/plugin/manifest.json`, then run it |

Package: https://github.com/mp3wizard/figma-console-mcp (fork) · Upstream source & docs: https://github.com/southleft/figma-console-mcp · https://docs.figma-console-mcp.southleft.com/setup

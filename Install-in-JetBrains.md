# Install in JetBrains

slipstream's MCP server runs in any JetBrains IDE that hosts the official AI Assistant / Junie MCP client: IntelliJ IDEA, PyCharm, WebStorm, GoLand, RustRover and Android Studio. You get the full `sp_*` toolset and the local dashboard. The Claude Code plugin surface (skills, slash commands, hooks, statusline) is not available here; the dashboard browser tab is the universal UI.

## Requirements

- A JetBrains IDE 2025.2 or newer with **AI Assistant** or **Junie** enabled and signed in. MCP host support ships in the AI Assistant settings.
- Node 20 or newer on your PATH.
- A local clone of slipstream, built once.

Check Node from the IDE terminal:

```
node --version
```

## Build the server once

```
git clone https://github.com/sarmakska/slipstream
cd slipstream
npm install
npm run build
```

This produces `dist/mcp/index.js`. Note the absolute path; you will paste it into the IDE config.

## Locate the MCP config file

JetBrains AI Assistant reads an `mcp.json` from your per-user config directory.

- **macOS**: `~/Library/Application Support/JetBrains/<ProductCode><Version>/mcp.json`
  for example `~/Library/Application Support/JetBrains/IntelliJIdea2025.2/mcp.json`.
- **Linux**: `~/.config/JetBrains/<ProductCode><Version>/mcp.json`.
- **Windows**: `%APPDATA%\JetBrains\<ProductCode><Version>\mcp.json`.

Product codes: `IntelliJIdea`, `PyCharm`, `WebStorm`, `GoLand`, `RustRover`, `AndroidStudio`. If the file does not exist, create it.

You can also reach this through Settings → Tools → AI Assistant → Model Context Protocol → Edit configuration.

## Paste the slipstream block

```json
{
  "mcpServers": {
    "slipstream": {
      "command": "node",
      "args": ["/absolute/path/to/slipstream/dist/mcp/index.js"]
    }
  }
}
```

If the file already has an `mcpServers` block, add the `slipstream` key alongside the existing entries.

## Restart the IDE

Fully restart the IDE (not just the AI Assistant tool window). On startup the AI Assistant spawns the slipstream MCP server over stdio and the dashboard server boots automatically.

## Verify the tools appear

Open the AI Assistant chat and ask:

```
list your MCP tools
```

You should see the 14 `sp_` tools: `sp_map`, `sp_symbol`, `sp_lines`, `sp_search`, `sp_search_memory`, `sp_timeline`, `sp_observations`, `sp_lessons`, `sp_savings`, `sp_budget`, `sp_dashboard`, `sp_remember`, `sp_recall`, `sp_mindmap`.

Then ask the agent to call `sp_dashboard`. It returns a `127.0.0.1` URL. Open it in your browser; the live dashboard fills in as the agent works.

## Troubleshooting

- **No tools listed.** Confirm `mcp.json` is the correct per-product path for your version. Settings → Tools → AI Assistant → Model Context Protocol shows the resolved path it actually loads.
- **"command not found: node" in the server log.** The IDE inherited a PATH without Node. Add a full path in the config, for example `"command": "/usr/local/bin/node"` on macOS or `"C:\\Program Files\\nodejs\\node.exe"` on Windows.
- **Server starts then exits immediately.** Re-run `npm run build` in the slipstream clone; the path in `args` must point at a built `dist/mcp/index.js`, not the TypeScript source.
- **Dashboard tab is empty.** Ask the agent to call `sp_map` first; the dashboard reflects MCP activity, so it stays quiet until a tool runs.
- **AI Assistant says MCP is disabled.** Some JetBrains channels require the MCP toggle in Settings → Tools → AI Assistant → Experimental features.

---
SarmaLinux . sarmalinux.com . [Repository](https://github.com/sarmakska/slipstream)

# Run it in any IDE

slipstream has two layers, and which ones you get depends on the editor.

- The full plugin: skills, hooks, slash commands, persistent memory, lossless compaction, the statusline and the live agent dashboard. This runs inside Claude Code.
- The MCP tools: the token-saving core (sp_map, sp_symbol, sp_lines and the memory tools). These speak the standard Model Context Protocol and run in any MCP-capable editor, including Antigravity, Cursor and Windsurf.

The table below is the short version.

| Editor | Plugin layer (skills, hooks, dashboard) | MCP tools |
|---|---|---|
| Claude Code CLI | yes | yes |
| Claude Code VS Code extension | yes | yes |
| Claude Code JetBrains extension | yes | yes |
| Antigravity IDE | no | yes, via MCP config |
| Cursor | no | yes, via MCP config |
| Windsurf | no | yes, via MCP config |
| Any other MCP client | no | yes, via MCP config |

## Claude Code: the full experience

Requirements: Claude Code (the CLI, the VS Code extension or the JetBrains extension) signed in, and Node 20 or newer on your PATH, because the hooks and the helper run on Node.

In the Claude Code chat:

```
/plugin marketplace add sarmakska/slipstream
/plugin install slipstream
```

Reload if prompted, then open your project and build the map once:

```
/slipstream:map
```

From there, work as normal and use the commands when you want them:

- `/slipstream:doctor` verifies the whole install and prints a pass or fail line per check.
- `/slipstream:status` shows the plan, the context budget and the mind map.
- `/slipstream:remember` and `/slipstream:recall` write and read durable memory.

At session start the dashboard boots, the memory index loads, and Claude is nudged to read the map before whole files.

## Any MCP-capable IDE

Editors like Antigravity, Cursor and Windsurf do not load Claude Code plugins, so the skills, hooks, slash commands and dashboard are not available in them. The MCP tools are, and they are the part that saves tokens.

Build the server once:

```
git clone https://github.com/sarmakska/slipstream
cd slipstream
pnpm install
pnpm build
```

That produces the server entry point at `dist/mcp/index.js`. Register it in your editor using its absolute path:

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

### Where the config lives

- Antigravity IDE: open Settings and find the MCP section, then add the block above.
- Cursor: put it in `.cursor/mcp.json` in the project root, or add it under Settings, then MCP.
- Windsurf: edit `~/.codeium/windsurf/mcp_config.json`, or add it under Settings, then Cascade MCP.
- Any other MCP client: add it wherever that client reads an `mcpServers` block.

### What you get

Once the server loads, the agent has these tools:

- `sp_map`: the compact project map, files and exported symbols and a one-line purpose, no file contents.
- `sp_symbol`: the source of a single declaration, used instead of reading a whole file.
- `sp_lines`: a specific line range.
- `sp_search`: locations matching a query, not contents.
- `sp_remember`, `sp_recall`, `sp_forget`: the memory store as tools.
- `sp_budget`: the current context budget.
- `sp_mindmap`: the project mind map as Mermaid.

Ask the agent to orient with `sp_map` first, then to read single declarations with `sp_symbol` rather than opening whole files. That is where the token saving comes from.

## Troubleshooting

- A slash command returns "Unknown command": the editor is not Claude Code, so the plugin layer is not loaded. Use the MCP path above, or open the project in Claude Code.
- The MCP server does not appear: confirm the path in the config is absolute and points at `dist/mcp/index.js`, that you ran `pnpm build`, and that `node --version` is 20 or newer. Test it directly with `printf '{"jsonrpc":"2.0","id":1,"method":"tools/list"}\n' | node dist/mcp/index.js`, which should print the tool list.
- Node not found: install Node 20 or newer and make sure it is on the PATH the editor uses.

SarmaLinux . sarmalinux.com . https://github.com/sarmakska/slipstream

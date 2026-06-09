# cua-driver MCP Config for Hermes

Run this command to get the Hermes-compatible MCP config:

```bash
/Users/ruanzihang/.local/bin/cua-driver mcp-config --client hermes
```

Output:
```yaml
# paste under mcp_servers in ~/.hermes/config.yaml,
# then run /reload-mcp inside Hermes:
mcp_servers:
  cua-driver:
    command: "/Users/ruanzihang/.local/bin/cua-driver"
    args: ["mcp"]
```

## Setting via hermes config

```bash
hermes config set mcp_servers.cua-driver.command "/Users/ruanzihang/.local/bin/cua-driver"
hermes config set mcp_servers.cua-driver.args '["mcp"]'
```

## Complete setup sequence

```bash
# 1. Install the driver
hermes computer-use install

# 2. Configure MCP
hermes config set mcp_servers.cua-driver.command "/Users/ruanzihang/.local/bin/cua-driver"
hermes config set mcp_servers.cua-driver.args '["mcp"]'

# 3. Verify
hermes computer-use status
hermes tools list | grep computer

# 4. Trigger macOS permissions prompt
open -n -g -a CuaDriver --args serve

# 5. In-session: /reload-mcp
```

## Supported Agent MCP Integrations

cua-driver supports multiple agents — run `cua-driver mcp-config --help` for the full list:
- Hermes: `mcp-config --client hermes`
- Claude Code: `mcp-config --client claude` (uses `claude mcp add-json`)
- Codex: `codex mcp add cua-driver -- /path/to/cua-driver mcp`
- Cursor: `mcp-config --client cursor` (writes to ~/.cursor/mcp.json)
- OpenCode: `mcp-config --client opencode`
- GitHub Copilot: `mcp-config --client copilot` (pastes into ~/.copilot/mcp-config.json)

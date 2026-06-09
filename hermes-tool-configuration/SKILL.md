---
name: hermes-tool-configuration
description: Configure Hermes Agent tools, toolsets, MCP servers, and plugins — especially on macOS where native desktop control and permissions are involved.
triggers:
  - "enable computer use on macOS"
  - "set up a new Hermes toolset"
  - "configure MCP server for Hermes"
  - "install a Hermes plugin"
  - "how to use macos-computer-use with Hermes"
  - "Hermes tools aren't working"
  - "add computer_use toolset"
  - "install cua-driver for Hermes"
---

# Hermes Tool Configuration

Setup and configuration of Hermes Agent tools, toolsets, MCP servers, and plugins. Focused on macOS-native features like `computer_use` where permissions and driver binaries are involved.

## Key Concepts

- **Available skills ≠ installed skills.** Skills listed in `<available_skills>` in the system prompt can be plugin-provided (built-in to Hermes), not necessarily file-based SKILL.md entries on disk. If `skill_view()` returns "not found", check `hermes tools` or `hermes plugins` instead.
- **Toolsets** are coarse-grained feature groups (e.g., `computer_use`, `hermes-cli`). Enable/disable via `hermes tools`.
- **Plugins** extend Hermes with providers, platforms, web search backends, etc. Managed via `hermes plugins`.
- **MCP servers** bridge Hermes to external tool providers (e.g., `cua-driver` for macOS desktop control).

## macOS Computer Use (`computer_use` toolset)

This toolset provides screenshot capture, mouse/keyboard control on macOS via the `cua-driver` binary.

### 1. Install cua-driver

```bash
hermes computer-use install
```

This downloads and installs `cua-driver` to `~/.local/bin/cua-driver`.

### 2. Configure MCP Server

```bash
# Get the Hermes MCP config snippet
~/.local/bin/cua-driver mcp-config --client hermes

# Add to config using hermes config set (NOT direct file edit — it refuses writes)
hermes config set mcp_servers.cua-driver.command "/Users/$USER/.local/bin/cua-driver"
hermes config set mcp_servers.cua-driver.args '["mcp"]'
```

### 3. Enable the toolset

```bash
hermes tools list | grep computer
# If disabled: hermes tools enable computer_use
```

### 4. Grant macOS Permissions

The user must manually grant two permissions in **System Settings → Privacy & Security**:
- **Accessibility** — allow the terminal / Hermes process
- **Screen Recording** — allow the terminal / Hermes process

To trigger the permission prompt:
```bash
open -n -g -a CuaDriver --args serve
```

### 5. Reload MCP

Inside a Hermes session, run `/reload-mcp` or restart the session.

### Verification

```bash
hermes computer-use status
# Should show: cua-driver: installed at ~/.local/bin/cua-driver (cua-driver x.y.z)
```

## Skills Manager Integration

Skills Manager (`xingkongliang/skills-manager`) is a Tauri desktop app + CLI for managing skills across AI tools, including Hermes. It has a skills.sh marketplace search and install capability.

### Building from source (macOS)

```bash
# Prerequisites: Node.js 18+, Rust toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"

# Clone and build CLI
gh repo clone xingkongliang/skills-manager  # or git clone
cd skills-manager
npm install
npm run cli:build

# Search and install skills
npm run -s cli -- skills search "search terms" --limit 10
npm run -s cli -- skills install owner/repo/skill-id
```

Skills installed via Skills Manager go to `~/.skills-manager/skills/` by default.

## Plugin Management

```bash
# List all plugins (including bundled, not-enabled ones)
hermes plugins list

# Enable a plugin
hermes plugins enable <name>

# Install from Git
hermes plugins install owner/repo
```

### Pitfalls

- `hermes config` is the canonical way to modify config — direct file writes to `~/.hermes/config.yaml` are refused by the patch/write_file tools.
- `hermes config set` can handle nested keys: `hermes config set mcp_servers.cua-driver.command "value"`.
- Array values in config need JSON syntax: `hermes config set key '["item1", "item2"]'`.
- After changing MCP config, `/reload-mcp` inside a session is required for changes to take effect.
- `gh` CLI may not be installed — fall back to `git clone https://github.com/...` when `gh repo clone` fails with "command not found".

## Reference Files

- `references/cua-driver-mcp.md` — Full MCP config output, setup sequence, and multi-agent integration commands.

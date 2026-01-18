---
description: Find and install Antigravity Skills or MCP Servers from Smithery.ai.
---

# Install Antigravity Skills Workflow

This workflow uses Smithery.ai as a unified entry point to install instruction-based Skills or tool-based MCP Servers.

## Step 1: Search on Smithery

1. Visit [smithery.ai](https://smithery.ai) to find the target resource.
2. Observe the buttons on the right or bottom of the page:
   - If there is only a **"Run"** button and it links to a GitHub subdirectory -> **Execute Option A (Skill)**.
   - If there is a **"Connect"** section providing an `npx smithery install` command -> **Execute Option B (MCP)**.

---

## Option A: Install Instruction Skill (via Smithery Link)

Suitable for pure Markdown instruction sets.

1. **Get Source**:
   - Click the GitHub icon on the Smithery page to get the specific repository URL.
     // turbo
   ```bash
   git clone --depth 1 <URL> temp_skill_clone
   ```
2. **Adapt & Migrate**:
   - Locate `SKILL.md`, replace "Claude" with "Antigravity" and ".claude" with ".agent".
   - **Define Target**: `~/.gemini/antigravity/skills/<name>` (Replace `~` with user's home directory).
   - **Check Existence**: If the target directory already exists, ask the user whether to overwrite or abort.
   - Move the folder to the target path.
3. **Cleanup**:
   - Windows (PowerShell): `if (Test-Path temp_skill_clone) { rm -Recurse -Force temp_skill_clone }`
   - Mac/Linux: `rm -rf temp_skill_clone`

---

## Option B: Install MCP Server (via Smithery CLI)

Suitable for services that provide tools by running code.

1. **Ensure Smithery CLI is available**:
   - Check if `smithery` is installed. If not, install it globally.
     // turbo

   ```bash
   smithery --version || npm install -g @smithery/cli
   ```

2. **Execute Installation**:
   // turbo

   ```bash
   smithery install <package-name> --client claude
   ```

3. **Sync Configuration**:
   - **Source**: Locate the Claude Desktop config file:
     - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
     - Mac: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Target**: `~/.gemini/antigravity/mcp_config.json`.
   - **Action**: Read the Source file's `mcpServers` section. Use JSON parsing tools to carefully merge the new server configuration into the Target file. Do not overwrite existing configurations.

4. **Restore Claude Config**:
   - Revert or remove the newly added server from the Claude Desktop config file to keep it clean (optional, if the user doesn't use Claude Desktop).

5. **Verify**: Run `/mcp` to confirm the service has started.

---

## Verification & Loading

- Confirm files are correctly written.
- Prompt the user to restart the session to activate new features.

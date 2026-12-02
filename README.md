# Manual Installation for Other Coding Agents

## Who This Guide Is For

The MATLAB® and Simulink® Agentic Toolkits connect AI coding agents to your local MATLAB installation for agentic workflows.

This guide uses the [Agentic Toolkit Installer (GitHub)](https://github.com/matlab/agentic-toolkit-installer) from MathWorks to install the MATLAB MCP Server, toolkits, and MATLAB toolboxes, and then shows you how to set up an AI coding agent that the installer does not configure, such as Cursor or Devin.

> [!IMPORTANT]
> If you use GitHub Copilot, OpenAI Codex, or Claude Code, the installer supports your agent directly. Follow the instructions in the [Agentic Toolkit Installer (GitHub)](https://github.com/matlab/agentic-toolkit-installer) README instead.

This guide is for coding agents that MathWorks does not yet officially support. It describes how to install and configure them using the same folder layout and skill markers as the installer. When MathWorks' official installer adds support for your agent, you run its `configure` command, and it takes over your setup with no extra cleanup.

## What You'll Do

1. Check for a previous setup
2. Install the toolkits
3. Configure your agent
4. Add skills
5. Verify

**Requirements:**

- **MATLAB:** R2023a or later for MATLAB and Simulink, or R2021a or later for MATLAB only
- **AI coding agents:** one or more agents that support MCP and skills
- **Operating system:** Windows (x64), Linux (x64), or macOS (Intel or Apple Silicon)

---

## Step 1 — Check for a Previous Setup

Before you install, remove anything an earlier setup left behind:

- **Links to skills.** If an earlier guide or script linked skills into `~/.agents/skills` or your agent's skills folder, delete the links that point into a toolkit's `skills-catalog` folder. Deleting a link does not change the toolkits.
- **`startup.m` lines.** Remove or comment out `addpath(...)` and `satk_initialize` lines from earlier setups.
- **Folders with a skill's name that are not from MathWorks.** Move them out of your agent's skills folder. Otherwise, the installer stops with an error when it later configures your agent.

> **Existing users:** The installer removes earlier toolkit installations, such as `setupAgenticToolkit` or the earlier agent-driven setup, when you run it interactively and confirm. For details, see [Migrating from a Previous Installation (GitHub)](https://github.com/matlab/simulink-agentic-toolkit/blob/main/Migrate-from-Previous-Installation.md).

---

## Step 2 — Install the Toolkits

Download the installer for your operating system, then run `install --skip-configure`. The `--skip-configure` option installs the MCP server, toolkits, and MATLAB toolboxes without configuring an agent.

#### Windows — PowerShell

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/matlab/agentic-toolkit-installer/releases/latest/download/agentic-toolkit-installer-windows-x64.exe" `
  -OutFile "agentic-toolkit-installer.exe"

.\agentic-toolkit-installer.exe install --skip-configure
```

#### Linux — Bash

```bash
curl -L -o agentic-toolkit-installer \
  https://github.com/matlab/agentic-toolkit-installer/releases/latest/download/agentic-toolkit-installer-linux-x64
chmod +x agentic-toolkit-installer

./agentic-toolkit-installer install --skip-configure
```

#### macOS — Terminal

Use `agentic-toolkit-installer-macos-arm64` for Apple Silicon or `agentic-toolkit-installer-macos-x64` for Intel.

```bash
curl -L -o agentic-toolkit-installer \
  https://github.com/matlab/agentic-toolkit-installer/releases/latest/download/agentic-toolkit-installer-macos-arm64
chmod +x agentic-toolkit-installer

./agentic-toolkit-installer install --skip-configure
```

> [!IMPORTANT]
> Run the installer interactively the first time, without `--non-interactive`. The installer removes a previous installation only when it asks you and you confirm.

You can add optional arguments to `install`, such as `--matlab-root=<path>` to select a specific MATLAB installation or `--disable-telemetry` to opt out of data collection. For the full list, see [`install` (GitHub)](https://github.com/matlab/agentic-toolkit-installer#install) in the Agentic Toolkit Installer README.

After the installer finishes, restart MATLAB. The toolboxes that the installer adds are on the MATLAB path only after a restart.

#### Find the Installed Paths

The installer keeps the toolkits, the MCP server, and its records in one storage folder. To find it, run `status` and read the `Storage:` line:

```
# Windows
.\agentic-toolkit-installer.exe status

# Linux/macOS
./agentic-toolkit-installer status
```

By default, `<storage-folder>` is:

| Operating system | Default `<storage-folder>` |
|---|---|
| Windows | `%APPDATA%\MathWorks\Agentic Toolkits\v1` |
| macOS | `~/Library/Application Support/MathWorks/Agentic Toolkits/v1` |
| Linux | `~/.local/share/MathWorks/Agentic Toolkits/v1` |

These paths contain spaces, so quote them in shell commands. On Windows, double each backslash in JSON (`C:\\Users\\...`), or use forward slashes.

Inside `<storage-folder>`:

| Path | Contents |
|---|---|
| `bin/matlab-mcp-server` (`bin\matlab-mcp-server.exe` on Windows) | The MATLAB MCP Server (`<mcp-server-binary>`) |
| `toolkits/simulink-agentic-toolkit/tools/tools.json` | The Simulink tools that the MCP server loads (`<simulink-tools-json>`) |
| `toolkits/<toolkit>/skills-catalog/<group>/<skill>/` | The skills. Each skill folder contains a `SKILL.md` file |
| `toolkits/<toolkit>/manifest.yaml` | The toolkit's skill groups. Groups marked `required: true` are always set up |
| `state.yaml` | What the installer installed and configured. The installer writes this file; do not edit it |

The `<toolkit>` folders are `matlab-agentic-toolkit` and `simulink-agentic-toolkit`.

---

## Step 3 — Configure Your Agent

> [!NOTE]
> This step is for agents other than Claude Code, OpenAI Codex, and GitHub Copilot. The installer's `configure` command works only for those three agents, so for any other agent, follow the steps below to configure it manually.

Open your agent's MCP settings and add a MATLAB server entry. In the examples below, replace `<mcp-server-binary>` and `<simulink-tools-json>` with the paths from [Step 2](#find-the-installed-paths). If a configuration file already exists, merge the MATLAB entry into it and preserve other server entries.

For Simulink, add `--extension-file=<simulink-tools-json>`, which adds the Simulink tools.

The server uses the default `auto` session mode: the agent works in a MATLAB session you have shared, or opens a new one when needed. For details, see [For Each MATLAB Agentic Session](#for-each-matlab-agentic-session).

#### Cursor — `~/.cursor/mcp.json`

This example is based on the [Cursor MCP configuration documentation](https://cursor.com/docs/mcp#using-mcpjson).

```json
{
  "mcpServers": {
    "matlab": {
      "command": "<mcp-server-binary>",
      "args": [
        "--extension-file=<simulink-tools-json>"
      ]
    }
  }
}
```

#### Devin — `~/.config/devin/mcp_config.json`

This example is based on the [Devin MCP configuration documentation](https://docs.devin.ai/cli/extensibility/mcp/configuration).

Devin connects to your local MATLAB only when it runs on your machine, as Devin Local or the Devin CLI. A cloud Devin session cannot reach your local MATLAB installation.

Add the server to `~/.config/devin/mcp_config.json` (`%APPDATA%\devin\mcp_config.json` on Windows). Devin versions before v3000.3 use the `mcpServers` key in `~/.config/devin/config.json` instead.

```json
{
  "mcpServers": {
    "matlab": {
      "command": "<mcp-server-binary>",
      "args": [
        "--extension-file=<simulink-tools-json>"
      ]
    }
  }
}
```

#### Any Other Agent

Each AI coding agent documents its own way to set up MCP servers. Refer to your agent's documentation for its MCP configuration format, then add the MATLAB MCP Server binary (`<mcp-server-binary>`) as the command and `--extension-file=<simulink-tools-json>` as the argument.

Use the name `matlab`. When the installer later configures your agent, it replaces the existing `matlab` entry.

### Additional Arguments

You can add optional arguments to the `args` list, such as the MATLAB installation to use. For the full list, see [Arguments (GitHub)](https://github.com/matlab/matlab-mcp-server#arguments) in the MATLAB MCP Server README.

For example, if MATLAB R2026b is installed in `C:\apps\MATLAB\R2026b`, add `--matlab-root`:

```json
"args": [
  "--extension-file=<simulink-tools-json>",
  "--matlab-root=C:\\apps\\MATLAB\\R2026b"
]
```

Save the configuration. Do not restart your agent yet.

---

## Step 4 — Add Skills

Skills give your agent proven MATLAB and Simulink workflows. You copy them into your agent's own skills folder and mark each copy, the same way the installer does.

#### Specify Your Skill Groups

Decide which skill groups you want, and make a note of them. We recommend a short list like this one:

```markdown
# MATLAB Skill Groups
- matlab-core (always include)
- matlab-programming
- signal-processing

# Simulink Skill Groups
- model-based-design-core (always include if you use Simulink)
- simulink-modeling
- simulink-simulation
```

Review the available skill groups here:

- [MATLAB Agentic Toolkit skills catalog (GitHub)](https://github.com/matlab/matlab-agentic-toolkit/tree/main/skills-catalog)
- [Simulink Agentic Toolkit skills catalog (GitHub)](https://github.com/matlab/simulink-agentic-toolkit/tree/main/skills-catalog)

For best results, install only the skill groups relevant to your work. Registering many groups at once can make skill selection less reliable.

#### Find Your Agent's Skills Folder

Use the skills folder from your agent's documentation:

| Agent | User scope (all projects) | Project scope |
|---|---|---|
| Cursor | `~/.cursor/skills` | `<project>/.cursor/skills` |
| Devin | `~/.config/devin/skills` | `<project>/.devin/skills` |
| Any other agent | See your agent's documentation | See your agent's documentation |

#### Copy the Skills

Your agent copies the skills for you. The prompt below follows the same rules as the installer, so that the installer can take over these copies later. For the full list of rules, see [Rules for Staying Compatible](#rules-for-staying-compatible).

In the prompt below, replace `<storage-folder>` with the location from [Step 2](#find-the-installed-paths), `<skills-folder>` with your agent's skills folder, and `<other groups>` with the extra groups from your note, each as `<toolkit>/<group>`, for example `matlab-agentic-toolkit/signal-processing`. MATLAB-only users can remove `model-based-design-core`. Then, in your agent, run:

##### PROMPT

```text
Copy MathWorks skills into my agent's skills folder. Follow these rules exactly.

Inputs:
- Storage folder: <storage-folder>
- Skills folder: <skills-folder>
- Skill groups: matlab-agentic-toolkit/matlab-core,
  simulink-agentic-toolkit/model-based-design-core, <other groups>

Rules:
1. Each skill is a folder that contains SKILL.md, at
   <storage-folder>/toolkits/<toolkit>/skills-catalog/<group>/<skill>/.
2. Copy each skill folder to <skills-folder>/<skill>/. Do not keep the toolkit
   or group folders. Copy the files; do not create symlinks, junctions, or
   shortcuts.
3. In each copy, create an empty file named .mathworks-managed (0 bytes).
4. Before copying, delete every folder in <skills-folder> that contains
   .mathworks-managed.
5. Never delete or replace a folder that does not contain .mathworks-managed.
   If one has the same name as a skill, skip that skill and tell me.
6. Do not change anything outside <skills-folder>.

First, show me the folders you will delete and the skills you will copy, then
wait for my OK. After copying, list each skill with its group and confirm that
each copy contains SKILL.md and an empty .mathworks-managed file.
```

Review the list the agent shows you before you approve it. After the copy, restart your agent so it loads the new skills.

#### Project Scope

To add skills for one project only, run the same prompt with the project's skills folder as `<skills-folder>`. Keep the core groups in the list as well as the project's extra groups, the same way the installer sets up project scope.

If the project uses Git, add the project's skills folder to `.gitignore`. The copies are replaced on every update.

---

## Step 5 — Verify

If you use Simulink, run this in MATLAB first:

#### MATLAB

```matlab
satk_doctor
```

`satk_doctor` checks the MATLAB path, the MATLAB MCP Server Toolbox, and session sharing, and suggests a fix for each warning. If no checks fail, the result is **PASS**.

Then restart your agent and ask it to list the MATLAB MCP tools.

Expected result:

- The agent lists 14 MATLAB MCP tools: 5 base MATLAB tools and 9 Simulink tools. MATLAB-only setups list the 5 base tools. Tool counts may change in future releases.
- The agent's skills list includes the MATLAB skills you copied in Step 4.

Then run the two tests below in order. The MATLAB test checks the base connection first, so if the Simulink test fails, you know the issue is specific to the Simulink setup.

#### Test MATLAB

In your agent, run:

##### PROMPT

```text
Create a variable named k with a value of 5 in the MATLAB workspace,
then plot a sine wave whose amplitude is the value of k.
```

Expected result:

- If no MATLAB session is shared, the agent opens a new MATLAB session.
- The MATLAB workspace contains a variable `k` with the value `5`.
- A figure shows a sine wave with an amplitude of 5.

#### Test Simulink

Simulink users only. In your agent, run:

##### PROMPT

```text
Open the Simulink example sldemo_househeat in MATLAB using
openExample("simulink_general/sldemo_househeatExample"),
then describe the structure of the model.
```

Expected result:

- The model opens in the same MATLAB session.
- The agent describes the model using the MCP tools, not by reading the `.slx` file directly.

---

## For Each MATLAB Agentic Session

With the default `auto` mode, ask your agent to do work in MATLAB. If no MATLAB session is shared, the agent opens a new one.

To have the agent work in a MATLAB session you already have open, such as one with your models and data loaded, run this in that session before asking the agent:

#### MATLAB

```matlab
shareMATLABSession();
```

If you share more than one MATLAB session, the agent connects to the session where you most recently ran `shareMATLABSession()`.

To share every session automatically, add `shareMATLABSession();` to your `startup.m` file. To find an existing file, run `which("startup.m")`. If none exists, create one in the folder returned by `userpath`.

> [!TIP]
> Keep your agent's working folder and the MATLAB current folder the same, so that files the agent creates or reads are where MATLAB expects them.

---

## Update the Toolkits or Change Skill Groups

MathWorks provides toolkit updates regularly, typically biweekly, so update your setup often to get the latest capabilities and fixes.

1. Download the latest installer ([Step 2](#step-2--install-the-toolkits)) and run `install --skip-configure` again.
2. Run the prompt from [Step 4](#copy-the-skills) again, with your current groups. The prompt deletes the marked copies first, so skills that were dropped and groups you removed are cleaned up.
3. Restart MATLAB and your agent.

Do not edit the copied skills. Your changes are lost on the next update. Put your own skills in folders without a `.mathworks-managed` file.

---

## When the Installer Supports Your Agent

When a new installer release adds support for your agent, run:

```
# Windows
.\agentic-toolkit-installer.exe configure

# Linux/macOS
./agentic-toolkit-installer configure
```

`configure` deletes your marked copies, copies the skills again, registers the MCP server, and records your agent in `state.yaml`. From then on, the installer manages your agent, and you no longer repeat Steps 3 and 4.

If the installer uses a different skills folder than the one you used, it does not see your copies there. Delete the folders that contain `.mathworks-managed` from your old folder, or skills appear twice.

---

## Rules for Staying Compatible

> [!IMPORTANT]
> - Do not edit `state.yaml` or add your agent to it. The installer writes it.
> - Do not move the storage folder, or create or edit the `.app-data-redirect` file next to it.
> - Do not link the skills or put them in `~/.agents/skills`. Use copies in your agent's own skills folder.
> - Do not add `.mathworks-managed` to your own skills. The installer deletes every folder that contains it.
> - Do not use another marker name. Create `.mathworks-managed` as an empty file, like the installer does.

---

## Uninstall

1. Delete the folders that contain `.mathworks-managed` from your agent's skills folders, at user scope and in each project.
2. Delete the `matlab` entry from your agent's MCP configuration.
3. Run the installer's [`uninstall` (GitHub)](https://github.com/matlab/agentic-toolkit-installer#uninstall) command to remove the toolkits, MATLAB toolboxes, and installer data:

   ```
   # Windows
   .\agentic-toolkit-installer.exe uninstall

   # Linux/macOS
   ./agentic-toolkit-installer uninstall
   ```

---

## Troubleshooting

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| The MCP server reports errors, fails to start, or disconnects | A startup argument is invalid, or a path is wrong | Read the MATLAB MCP Server log; the error message gives its location. Your agent's MCP log may also show startup errors |
| `shareMATLABSession` is not found | MATLAB was already running when the installer added the toolbox | Restart MATLAB. If it is still missing, rerun `install --skip-configure` |
| A tool call fails with `no valid MATLAB environments found` | No shared session exists, and the server cannot find MATLAB to start one. This is common on macOS | Add `--matlab-root`, as described in [macOS: `no valid MATLAB environments found`](#macos-no-valid-matlab-environments-found). Then restart the agent |
| The agent does not see the MATLAB tools | The agent was not restarted, or the MCP server is turned off | Restart your agent. In Cursor, check that the `matlab` MCP server is enabled in Cursor Settings. For other agents, check the agent's list of MCP servers |
| The agent opens a new MATLAB session instead of using yours | Your session was not shared before the agent connected | Run `shareMATLABSession()` in your MATLAB session, then restart the agent |
| Only the 5 base tools appear; Simulink tools are missing | The `--extension-file` path is wrong, or the agent was not restarted | Check the `tools.json` path against [Find the Installed Paths](#find-the-installed-paths), then restart the agent |
| The agent skips a skill because a folder with its name already exists | A folder with a skill's name exists without the `.mathworks-managed` file | Move that folder out of the skills folder, then run the prompt again |
| `configure` stops with "already exists and is not managed by MathWorks" | Same cause, when the installer configures your agent | Move that folder out of the skills folder, then run `configure` again |
| `satk_doctor` warns about legacy `setupAgenticToolkit` files | Files from an earlier installation remain | See [Migrating from a Previous Installation (GitHub)](https://github.com/matlab/simulink-agentic-toolkit/blob/main/Migrate-from-Previous-Installation.md) |
| `satk_initialize` prints a deprecation warning | A leftover call from an earlier setup | Remove `satk_initialize` from `startup.m` and your scripts |
| Skills are registered but do not trigger reliably | Too many or overlapping skill groups are registered | Reduce the registered groups, or invoke the skill by name |

---

## Known Issues and Limitations

- When Cursor and Claude Code or Codex are both installed, skills might appear twice in Cursor, because Cursor also reads `~/.claude/skills` and `~/.codex/skills`. To avoid this, turn off **Cursor Settings > Chat > Third-Party Imports > Include Third-Party Plugins, Skills, and Other Configs**. For details, see [Cursor skill directories](https://cursor.com/docs/skills#skill-directories).
- On macOS, the server might not find MATLAB in `auto` mode. For details, see the next section.

### macOS: `no valid MATLAB environments found`

In `auto` mode, the server starts MATLAB by finding `matlab` on the system `PATH`. On macOS, MATLAB is an app bundle, so it is usually not on the `PATH`. To fix it, add `--matlab-root` to `args` with the path of the `.app` bundle:

```json
"args": [
  "--extension-file=<simulink-tools-json>",
  "--matlab-root=/Applications/MATLAB_R2026b.app"
]
```

Then restart your agent. The server keeps its first MATLAB search result until it restarts.

---

## Data Collection

The Agentic Toolkit Installer and the MATLAB MCP Server may collect fully anonymized usage information and send it to MathWorks. This data collection is on by default. To opt out, add `--disable-telemetry` when you run `install`, and add it to the MCP server arguments in Step 3. For details, see [Data Collection (GitHub)](https://github.com/matlab/agentic-toolkit-installer#data-collection) in the Agentic Toolkit Installer README.

## Security Considerations

When you use the toolkits and the MATLAB MCP Server, review and validate tool calls before you run them, and keep a human in the loop for important actions. For more information, see [Security Considerations (MCP)](https://modelcontextprotocol.io/specification/latest/server/tools#security-considerations).

## Licensing and Usage

The toolkits, the MATLAB MCP Server, and the Agentic Toolkit Installer are MathWorks software, covered by their own licenses. MCP servers are only permitted to be used with MATLAB in accordance with the MathWorks Software License Agreement, and must not be shared by multiple users.

## Contact Support

For issues with the toolkits, the MATLAB MCP Server, or the installer, see [Contact Support (GitHub)](https://github.com/matlab/agentic-toolkit-installer#contact-support) in the Agentic Toolkit Installer README.

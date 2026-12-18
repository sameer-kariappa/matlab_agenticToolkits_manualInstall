# Manual Installation for Other Coding Agents

**README version 1.1** · Tested with:

- Agentic Toolkit Installer v0.5.0
- MATLAB MCP Server v0.17.0
- MATLAB Agentic Toolkit MATK-2026.12.b
- Simulink Agentic Toolkit SATK-2026.12.c

## Who This Guide Is For

The MATLAB® and Simulink® Agentic Toolkits connect AI coding agents to your local MATLAB installation for agentic workflows.

This guide uses MathWorks' [Agentic Toolkit Installer (GitHub)](https://github.com/matlab/agentic-toolkit-installer) to install the toolkits, and explains how to configure your AI coding agent, such as Cursor or Devin, to use them.

> [!IMPORTANT]
> If you use GitHub Copilot, OpenAI Codex, Claude Code, or OpenCode, the installer supports your agent directly. Follow the instructions in the [Agentic Toolkit Installer (GitHub)](https://github.com/matlab/agentic-toolkit-installer) README instead.

This guide is for coding agents that MathWorks does not yet officially support. It describes how to install and configure them using the same folder layout and skill markers as the installer. When MathWorks' official installer adds support for your agent, you run its `configure` command, and it takes over your setup with no extra cleanup.

## What You'll Do

1. Check for a previous setup
2. Install the toolkits
3. Configure your agent
4. Add skills
5. Verify

**Requirements:**

- **MATLAB:** R2023a or later for MATLAB and Simulink, or R2021a or later for MATLAB only
- **AI coding agents:** one or more agents that support:
  - MCP servers that the agent starts as a command (stdio transport)
  - Skills in the [Agent Skills](https://agentskills.io/home) format, where each skill is a folder that contains a `SKILL.md` file
- **Operating system:** Windows (x64), Linux (x64), or macOS (Intel or Apple Silicon)

---

## Step 1 — Check for a Previous Setup

If you previously installed the Agentic Toolkits or the MATLAB MCP Server in any form, remove it first.

#### Remove Old Add-Ons

If you previously used `agenticToolkitInstaller.mltbx` or the MATLAB MCP Core Server, run this code in MATLAB. It runs `setupAgenticToolkit("uninstall")` if the earlier installer is present, then removes the old **MathWorks Agentic Toolkit Setup** and **MATLAB MCP Core Server Toolbox** add-ons, if they are installed.

The installer can also remove these in Step 2, but it can take a long time or stop responding while it does. Removing them first makes Step 2 faster and more reliable.

##### MATLAB

```matlab
% Remove the earlier installation, if present
if exist("setupAgenticToolkit", "file")
    setupAgenticToolkit("uninstall");
end

% Remove old add-ons, if present
installed = matlab.addons.installedAddons;
for name = ["MathWorks Agentic Toolkit Setup", "MATLAB MCP Core Server Toolbox"]
    ids = unique(installed.Identifier(installed.Name == name));
    for id = ids'
        matlab.addons.uninstall(id, "All", true);
    end
end
```

For details, see [Migrating from a Previous Installation (GitHub)](https://github.com/matlab/simulink-agentic-toolkit/blob/main/Migrate-from-Previous-Installation.md).

#### Remove Other Leftovers

- **Old MCP server entries.** Delete any earlier `matlab` or `simulink` MCP server entry from your agent's MCP configuration. You add the new entry in Step 3.
- **Links to skills and old skill copies.** If an earlier guide or script linked skills into `~/.agents/skills` or your agent's skills folder, delete those links. Also delete any MATLAB or Simulink skills you copied there by hand.
- **Old toolkit folder.** If the following folder exists, delete it and its contents:
  - Windows: `%USERPROFILE%\.matlab\agentic-toolkits`
  - Linux and macOS: `~/.matlab/agentic-toolkits`
- **`startup.m` lines.** Remove or comment out `addpath(...)` and `satk_initialize` lines from earlier setups.
- **Folders with a skill's name that are not from MathWorks.** Move them out of your agent's skills folder. Otherwise, the installer stops with an error when it later configures your agent.

#### Close MATLAB

Close all running MATLAB sessions before you continue to Step 2.

---

## Step 2 — Install the Toolkits

Download the installer for your operating system, then run `install --skip-configure`. The `--skip-configure` option installs the MCP server, toolkits, and MATLAB toolboxes without configuring an agent.

Specify your MATLAB installation with `--matlab-root`, which we refer to as `<matlabroot>`. Do not include `/bin` in the path. Replace the example paths below with your own. To set up more than one MATLAB installation, specify `--matlab-root` once for each installation.

#### Windows — PowerShell

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/matlab/agentic-toolkit-installer/releases/latest/download/agentic-toolkit-installer-windows-x64.exe" `
  -OutFile "agentic-toolkit-installer.exe"

.\agentic-toolkit-installer.exe install --skip-configure --matlab-root "C:\Program Files\MATLAB\R2026b"
```

#### Linux — Bash

```bash
curl -L -o agentic-toolkit-installer \
  https://github.com/matlab/agentic-toolkit-installer/releases/latest/download/agentic-toolkit-installer-linux-x64
chmod +x agentic-toolkit-installer

./agentic-toolkit-installer install --skip-configure --matlab-root /usr/local/MATLAB/R2026b
```

#### macOS — Terminal

Use `agentic-toolkit-installer-macos-arm64` for Apple Silicon or `agentic-toolkit-installer-macos-x64` for Intel.

```bash
curl -L -o agentic-toolkit-installer \
  https://github.com/matlab/agentic-toolkit-installer/releases/latest/download/agentic-toolkit-installer-macos-arm64
chmod +x agentic-toolkit-installer

./agentic-toolkit-installer install --skip-configure --matlab-root /Applications/MATLAB_R2026b.app
```

You can add other optional arguments to `install`, such as `--disable-telemetry` to opt out of data collection. For the full list, see [`install` (GitHub)](https://github.com/matlab/agentic-toolkit-installer#install) in the Agentic Toolkit Installer README.

The installer also installs the Polyspace Agentic Toolkit. This guide covers MATLAB and Simulink only. For Polyspace, see [Polyspace Agentic Toolkit (GitHub)](https://github.com/mathworks/polyspace-agentic-toolkit).

After the installer finishes, restart MATLAB. The toolboxes that the installer adds are on the MATLAB path only after a restart.

#### Find the Installed Paths

The installer keeps the toolkits, the MCP server, and its records in one storage folder, `<storage-folder>`. To confirm where it is, run `status` and read the `Storage:` line.

##### Windows — PowerShell

```powershell
.\agentic-toolkit-installer.exe status
```

##### Linux or macOS — Bash

```bash
./agentic-toolkit-installer status
```

For example, on Windows, the `status` output starts like this. The `Storage:` line shows `<storage-folder>`:

```text
agentic-toolkit-installer v0.5.0

Storage: C:\Users\<username>\AppData\Roaming\MathWorks\Agentic Toolkits\v1
...
```

##### Note These Paths

By default, `<storage-folder>` is:

| Operating system | Default `<storage-folder>` |
|---|---|
| Windows | `%APPDATA%\MathWorks\Agentic Toolkits\v1` |
| macOS | `~/Library/Application Support/MathWorks/Agentic Toolkits/v1` |
| Linux | `~/.MathWorks/AgenticToolkits/v1` |

The paths of the MCP server, the MATLAB and Simulink tools, and the skills are:

| Path | Windows | Linux or macOS |
|---|---|---|
| `<mcp-server-binary>` | `<storage-folder>\bin\matlab-mcp-server.exe` | `<storage-folder>/bin/matlab-mcp-server` |
| `<matlab-tools-json>` | `<storage-folder>\toolkits\matlab-agentic-toolkit\tools-catalog\matlab-core\tools.json` | `<storage-folder>/toolkits/matlab-agentic-toolkit/tools-catalog/matlab-core/tools.json` |
| `<simulink-tools-json>` | `<storage-folder>\toolkits\simulink-agentic-toolkit\tools\tools.json` | `<storage-folder>/toolkits/simulink-agentic-toolkit/tools/tools.json` |
| MATLAB skills | `<storage-folder>\toolkits\matlab-agentic-toolkit\skills-catalog\<group>\<skill>\` | `<storage-folder>/toolkits/matlab-agentic-toolkit/skills-catalog/<group>/<skill>/` |
| Simulink skills | `<storage-folder>\toolkits\simulink-agentic-toolkit\skills-catalog\<group>\<skill>\` | `<storage-folder>/toolkits/simulink-agentic-toolkit/skills-catalog/<group>/<skill>/` |

Make a note of these paths. You need them in Steps 3 and 4. Use full paths, because shortcuts such as `~` and `%APPDATA%` might not be expanded in your agent's configuration. On Windows, double each backslash in JSON (`C:\\Users\\...`), or use forward slashes.

---

## Step 3 — Configure Your Agent

> [!NOTE]
> This step is for agents other than Claude Code, OpenAI Codex, GitHub Copilot, and OpenCode. The installer's `configure` command works only for those agents, so for any other agent, follow the steps below to configure it manually.

Open your agent's MCP settings and add a MATLAB server entry. In the examples below, replace `<mcp-server-binary>`, `<matlab-tools-json>`, and `<simulink-tools-json>` with the paths from [Step 2: Note These Paths](#note-these-paths), and `<matlabroot>` with your MATLAB installation. If a configuration file already exists, merge the MATLAB entry into it and preserve other server entries.

Add these arguments:

- `--matlab-root=<matlabroot>`, the MATLAB installation you specified in [Step 2](#step-2--install-the-toolkits). The server uses it to start MATLAB when no session is shared.
- `--extension-file=<matlab-tools-json>`, which adds the MATLAB Agentic Toolkit tools, such as the MATLAB desktop tools.
- For Simulink, `--extension-file=<simulink-tools-json>`, which adds the Simulink tools.

Add one `--extension-file` argument for each toolkit `tools.json` file.

The server uses the default `auto` session mode: the agent works in a MATLAB session you have shared, or opens a new one when needed. For details, see [For Each MATLAB Agentic Session](#for-each-matlab-agentic-session).

#### Cursor — `~/.cursor/mcp.json`

This example is based on the [Cursor MCP configuration documentation](https://cursor.com/docs/mcp#using-mcpjson).

```json
{
  "mcpServers": {
    "matlab": {
      "command": "<mcp-server-binary>",
      "args": [
        "--matlab-root=<matlabroot>",
        "--extension-file=<matlab-tools-json>",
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
        "--matlab-root=<matlabroot>",
        "--extension-file=<matlab-tools-json>",
        "--extension-file=<simulink-tools-json>"
      ]
    }
  }
}
```

#### Any Other Agent

Each AI coding agent documents its own way to set up MCP servers. Refer to your agent's documentation for its MCP configuration format, then add the MATLAB MCP Server binary (`<mcp-server-binary>`) as the command and the arguments above.

Use the name `matlab`. When the installer later configures your agent, it replaces the existing `matlab` entry.

### Additional Arguments

You can add other optional arguments to the `args` list. For the full list, see [Arguments (GitHub)](https://github.com/matlab/matlab-mcp-server#arguments) in the MATLAB MCP Server README.

For example, on Windows with MATLAB R2026b installed in `C:\Program Files\MATLAB\R2026b`, and with data collection turned off:

```json
"args": [
  "--matlab-root=C:\\Program Files\\MATLAB\\R2026b",
  "--extension-file=<matlab-tools-json>",
  "--extension-file=<simulink-tools-json>",
  "--disable-telemetry"
]
```

### Tool Timeout

Many MATLAB operations, such as simulations and test suites, take longer than the default tool timeout of some agents. If your agent has a tool timeout setting for MCP servers, increase it, for example to 600 seconds.

Save the configuration. Do not restart your agent yet.

---

## Step 4 — Add Skills

Skills give your agent proven MATLAB and Simulink workflows. You copy them into your agent's own skills folder and mark each copy, the same way the installer does.

#### Specify Your Skill Groups

Decide which skill groups you want, and make a note of them. We recommend a short list like this one:

```markdown
# MATLAB Skill Groups
- matlab-core (recommended)
- matlab-programming
- signal-processing

# Simulink Skill Groups
- model-based-design-core (recommended if you use Simulink)
- simulink-modeling
- simulink-simulation
```

Review the available skill groups here:

- [MATLAB Agentic Toolkit skills catalog (GitHub)](https://github.com/matlab/matlab-agentic-toolkit/tree/main/skills-catalog)
- [Simulink Agentic Toolkit skills catalog (GitHub)](https://github.com/matlab/simulink-agentic-toolkit/tree/main/skills-catalog)

Some skill groups require additional MathWorks products. To check, see the `requires-products` field of each group in the toolkit's `manifest.yaml` file, in `<storage-folder>/toolkits/matlab-agentic-toolkit` or `<storage-folder>/toolkits/simulink-agentic-toolkit`.

For best results, install only the skill groups relevant to your work. Registering many groups at once can make skill selection less reliable.

#### Find Your Agent's Skills Folder

Use the skills folder from your agent's documentation:

| Agent | User scope (all projects) | Project scope |
|---|---|---|
| Cursor | `~/.cursor/skills` | `<project>/.cursor/skills` |
| Devin | `~/.config/devin/skills` | `<project>/.devin/skills` |
| Any other agent | See your agent's documentation | See your agent's documentation |

#### Copy the Skills

Have your agent copy the skills for you. In the prompt below, replace `<storage-folder>` with the location from [Step 2: Note These Paths](#note-these-paths), `<skills-folder>` with your agent's skills folder, and `<other groups>` with the extra groups from your note, such as `matlab-agentic-toolkit/signal-processing`. Then run the prompt in your agent:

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

Restart MATLAB and your agent. If you use Simulink, run this in MATLAB first:

#### MATLAB

```matlab
satk_doctor
```

`satk_doctor` reports the installed toolkit version and MCP server binary, checks the MATLAB path, the MATLAB MCP Server Toolbox, and session sharing, and suggests a fix for each warning. If no checks fail, the result is **PASS**.

Then restart your agent and ask it to list the MATLAB MCP tools.

Expected result:

- The agent lists the `matlab` MCP server with tools from each part of the setup:
  - MATLAB MCP Server tools, such as `evaluate_matlab_code`
  - MATLAB Agentic Toolkit tools, such as `read_matlab_desktop` (MATLAB R2025a or later)
  - Simulink Agentic Toolkit tools, such as `model_read` (Simulink users)
- The agent's skills list includes the MATLAB and Simulink skills you copied in Step 4.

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
4. Check the [Change Log](#change-log). If a new README version lists a setup change, such as a new extension file, apply it once.

Most toolkit releases need only these steps. New, renamed, and removed skills are handled by step 2.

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

4. Check the MATLAB add-ons. The `uninstall` command removes MATLAB toolboxes only from the MATLAB installations it detects. If the output shows that some were left in place, uninstall the **Simulink Agentic Toolkit** and **MATLAB MCP Server Toolbox** add-ons with the Add-On Manager in MATLAB.

---

## Troubleshooting

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| The MCP server reports errors, fails to start, or disconnects | A startup argument is invalid, a path is wrong, or a path uses `~` or an environment variable | Read the MATLAB MCP Server log; the error message gives its location. Your agent's MCP log may also show startup errors |
| Installer output shows `Unable to find MATLAB` | The installer did not find MATLAB at the `--matlab-root` path, so it did not install the MATLAB toolboxes | Run `install --skip-configure` again with the correct `--matlab-root`, and check that the output includes `Installing toolkits for R20xx` |
| `shareMATLABSession`, `satk_doctor`, or MCP tools fail with "Undefined function" | MATLAB was running during installation, or the installer did not find MATLAB | Restart MATLAB. If the problem continues, run `install --skip-configure` again with `--matlab-root` |
| A tool call fails with `no valid MATLAB environments found` | No MATLAB session is shared, and the MCP server arguments do not include `--matlab-root`. This is common on macOS | Add `--matlab-root=<matlabroot>` to the MCP server arguments, as in [Step 3](#step-3--configure-your-agent), then restart your agent. The server keeps its first MATLAB search result until it restarts |
| The agent does not see the MATLAB tools | The agent was not restarted, or the MCP server is turned off | Restart your agent. In Cursor, check that the `matlab` MCP server is enabled in Cursor Settings. For other agents, check the agent's list of MCP servers |
| The agent opens a new MATLAB session instead of using yours | Your session was not shared before the agent connected | Run `shareMATLABSession()` in your MATLAB session, then restart the agent |
| MATLAB desktop tools or Simulink tools are missing | An `--extension-file` path is wrong, the agent was not restarted, or, for the MATLAB desktop tools, MATLAB is older than R2025a | Check the `tools.json` paths against [Note These Paths](#note-these-paths), then restart the agent |
| The agent skips a skill because a folder with its name already exists | A folder with a skill's name exists without the `.mathworks-managed` file | Move that folder out of the skills folder, then run the prompt again |
| `configure` stops with "already exists and is not managed by MathWorks" | Same cause, when the installer configures your agent | Move that folder out of the skills folder, then run `configure` again |
| `satk_doctor` warns about legacy `setupAgenticToolkit` files | Files from an earlier installation remain | See [Migrating from a Previous Installation (GitHub)](https://github.com/matlab/simulink-agentic-toolkit/blob/main/Migrate-from-Previous-Installation.md) |
| On Linux, MATLAB code runs but no MATLAB desktop or figure windows appear | The agent does not pass the `DISPLAY` environment variable to the MCP server | Add `DISPLAY` to the environment variables of the `matlab` MCP server entry, as your agent's MCP settings allow, then restart your agent |
| `satk_initialize` prints a deprecation warning | A leftover call from an earlier setup | Remove `satk_initialize` from `startup.m` and your scripts |
| macOS blocks the MATLAB MCP Server binary | Gatekeeper quarantine | Run `xattr -d com.apple.quarantine "<storage-folder>/bin/matlab-mcp-server"` |
| Tool calls time out | The agent's default tool timeout is too short for MATLAB | Increase the MCP tool timeout in your agent's settings, as in [Tool Timeout](#tool-timeout) |
| The agent lists the `matlab` server twice | The server is registered at more than one scope, or an entry from a previous installation remains | Keep one `matlab` entry |
| The agent lists the skills twice | The skills are in more than one folder that the agent reads, for example because the agent also reads another agent's skills folder | Remove the duplicate copies, or turn off reading other agents' skills folders in your agent's settings |
| Skills are registered but do not trigger reliably | Too many or overlapping skill groups are registered | Reduce the registered groups, or invoke the skill by name |

---

## Known Issues and Limitations

- When Cursor and Claude Code or Codex are both installed, skills might appear twice in Cursor, because Cursor also reads `~/.claude/skills` and `~/.codex/skills`. To avoid this, turn off **Cursor Settings > Chat > Third-Party Imports > Include Third-Party Plugins, Skills, and Other Configs**. For details, see [Cursor skill directories](https://cursor.com/docs/skills#skill-directories).

---

## Data Collection

The Agentic Toolkit Installer and the MATLAB MCP Server may collect fully anonymized usage information and send it to MathWorks. This data collection is on by default. To opt out, add `--disable-telemetry` when you run `install`, and add it to the MCP server arguments in Step 3. For details, see [Data Collection (GitHub)](https://github.com/matlab/agentic-toolkit-installer#data-collection) in the Agentic Toolkit Installer README.

## Security Considerations

When you use the toolkits and the MATLAB MCP Server, review and validate tool calls before you run them, and keep a human in the loop for important actions. For more information, see [Security Considerations (MCP)](https://modelcontextprotocol.io/specification/latest/server/tools#security-considerations).

## Licensing and Usage

The toolkits, the MATLAB MCP Server, and the Agentic Toolkit Installer are MathWorks software, covered by their own licenses. MCP servers are only permitted to be used with MATLAB in accordance with the MathWorks Software License Agreement, and must not be shared by multiple users.

## Contact Support

For issues with the toolkits, the MATLAB MCP Server, or the installer, see [Contact Support (GitHub)](https://github.com/matlab/agentic-toolkit-installer#contact-support) in the Agentic Toolkit Installer README.

## Change Log

| Version | Date | Tested with | Changes |
|---|---|---|---|
| 1.1 | 2026-12-18 | Agentic Toolkit Installer v0.5.0, MATLAB MCP Server v0.17.0, MATK-2026.12.b, SATK-2026.12.c | No setup changes; existing setups only need the usual update steps. OpenCode is now supported by the installer. Notes that the installer also installs the Polyspace Agentic Toolkit, which this guide does not cover. Adds a Linux troubleshooting row for missing MATLAB windows (`DISPLAY`). `satk_doctor` now also reports the toolkit version and MCP server binary. |
| 1.0 | 2026-12-08 | Agentic Toolkit Installer v0.4.0, MATLAB MCP Server v0.16.2, MATK-2026.12.a, SATK-2026.12.a | Baseline version. Adds the MATLAB Agentic Toolkit extension file (`<matlab-tools-json>`) for the MATLAB desktop tools. Verification checks tool names instead of tool counts. `matlab-core` and `model-based-design-core` are recommended rather than required. |

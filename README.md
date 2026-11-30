# MATLAB and Simulink Agentic Setup — Quick Setup with the Agentic Toolkit Installer

## Who This Guide Is For

The MATLAB® and Simulink® Agentic Toolkits (ATKs) connect AI coding agents to your local MATLAB installation for agentic workflows.

This guide uses the [Agentic Toolkit Installer (GitHub)](https://github.com/matlab/agentic-toolkit-installer) from MathWorks to set up the MATLAB MCP Server, toolkits, and MATLAB toolboxes for AI coding agents that the installer does not configure, such as Cursor or Devin. The installer handles the MATLAB side, and you add the agent configuration yourself.

> [!IMPORTANT]
> If you use GitHub Copilot, OpenAI Codex, or Claude Code, the installer supports your agent directly. Follow the instructions in the [Agentic Toolkit Installer (GitHub)](https://github.com/matlab/agentic-toolkit-installer) README instead. This guide is for agents the installer does not configure.

## What You'll Do

1. Check for a previous setup
2. Run the installer
3. Configure your agent
4. Register the core skills
5. Verify
6. Add skills for your projects

**Estimated setup time:** 10–15 minutes

**Requirements:**

- **MATLAB:** R2023a or later for MATLAB and Simulink, or R2021a or later for MATLAB only
- **AI coding agents:** one or more agents that support MCP
- **Operating system:** Windows (x64), Linux (x64), or macOS (Intel or Apple Silicon)

---

## Step 1 — Check for a Previous Setup

If you set up the toolkits before, with `setupAgenticToolkit` or the earlier agent-driven setup, the installer finds that setup in Step 2 and asks to remove it. Close your coding agents before you run the installer.

The installer does not edit `startup.m`. If you added the Simulink Agentic Toolkit to your `startup.m` file, remove the `addpath(...)` and `satk_initialize` lines from that file yourself. For details, see [Migrating from a Previous Installation](https://github.com/matlab/simulink-agentic-toolkit/blob/main/Migrate-from-Previous-Installation.md).

---

## Step 2 — Run the Installer

Download the installer for your operating system, then run `install --skip-configure`. The `--skip-configure` option sets up the MCP server, toolkits, and toolboxes without configuring an agent.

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

If the installer asks to remove a previous installation, confirm.

You can add optional arguments to `install`, such as `--matlab-root="<path>"` to select a specific MATLAB installation or `--disable-telemetry` to opt out of telemetry. For the full list, see [`install` (GitHub)](https://github.com/matlab/agentic-toolkit-installer#install) in the Agentic Toolkit Installer README.

#### Find the Installed Paths

Run `status` to see the installed toolkit versions, the MATLAB installations that were set up, and the storage folder that holds the MCP server binary and toolkits. You need these paths in Steps 3, 4, and 6.

Windows (PowerShell):

```powershell
.\agentic-toolkit-installer.exe status
```

Linux or macOS:

```bash
./agentic-toolkit-installer status
```

The `Storage:` line in the output shows `<storage-folder>`. The other paths are inside it:

| Path | Location inside `<storage-folder>` |
|---|---|
| `<mcp-server-binary>` — the MATLAB MCP Server binary | `bin/matlab-mcp-server` (`bin\matlab-mcp-server.exe` on Windows) |
| `<simulink-tools-json>` — the Simulink Agentic Toolkit `tools.json` file | `toolkits/simulink-agentic-toolkit/tools/tools.json` |
| `<toolkits-folder>` — the folder containing both toolkits | `toolkits` |

In `<toolkits-folder>`, the MATLAB toolkit is `matlab-agentic-toolkit` and the Simulink toolkit is `simulink-agentic-toolkit`.

By default, `<storage-folder>` is:

| Operating system | Default `<storage-folder>` |
|---|---|
| Windows | `%LOCALAPPDATA%\MathWorks\Agentic Toolkits\v1` |
| macOS | `~/Library/Application Support/MathWorks/Agentic Toolkits/v1` |
| Linux | `~/.local/share/MathWorks/Agentic Toolkits/v1` |

These paths contain spaces, so quote them in shell commands. JSON values need no extra quoting.

---

## Step 3 — Configure Your Agent

> [!NOTE]
> This step is for agents other than Claude Code, OpenAI Codex, and GitHub Copilot. The installer's `configure` command works only for those three agents, so for any other agent, follow the steps below to configure it manually.

Open your agent's MCP settings and add a MATLAB server entry. In the examples below, replace `<mcp-server-binary>` and `<simulink-tools-json>` with the paths from [Step 2](#find-the-installed-paths). If a configuration file already exists, merge the MATLAB entry into it and preserve other server entries. If it already has a `matlab` entry from a previous setup, for example one that points to `matlab-mcp-core-server` or `.matlab/agentic-toolkits`, replace that entry instead of adding a second one.

The required argument is `--extension-file=<simulink-tools-json>`, which adds the Simulink tools. MATLAB-only users can omit it.

The server uses the default `auto` session mode: the agent works in a MATLAB session you have shared, or opens a new one when needed. For other options, see [For Each MATLAB Agentic Session](#for-each-matlab-agentic-session).

#### Cursor — `.cursor/mcp.json` or `~/.cursor/mcp.json`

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

Add the server to the user-level file, `~/.config/devin/mcp_config.json` (`%APPDATA%\devin\mcp_config.json` on Windows), or to `.devin/mcp_config.json` in a project. Devin versions before v3000.3 use the `mcpServers` key in `~/.config/devin/config.json` instead.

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

## Step 4 — Register the Core Skills

Register `matlab-core` for all users and `model-based-design-core` for Simulink users. These core skills apply to every project.

In the prompt below, replace `<toolkits-folder>` with the location from [Step 2](#find-the-installed-paths). Then, in your agent, run:

#### PROMPT

```text
Register the skills in these folders as user-level skills, in ~/.agents/skills
or the user-level skills folder this agent reads. Create a symlink (or a directory
junction on Windows) for each skill folder rather than copying it, so toolkit
updates to these skills apply automatically:
<toolkits-folder>/matlab-agentic-toolkit/skills-catalog/matlab-core
<toolkits-folder>/simulink-agentic-toolkit/skills-catalog/model-based-design-core
If a skill folder with the same name already exists, do not replace it; tell me instead.
Tell me what you changed so I can verify it.
```

> [!NOTE]
> Each link points to one skill folder. A toolkit update refreshes the skills you linked, but it does not link skills that the update adds to a group, and a skill that the update renames or removes leaves a broken link. After an update that changes the skills in a group, run the prompt again. If your agent does not load linked skills, ask it to copy the skill folders instead. Copies do not update, so run the prompt again after each update.

---

## Step 5 — Verify

Restart your agent and ask it to list the MATLAB MCP tools.

Expected result:

- The agent lists 14 MATLAB MCP tools: 5 base MATLAB tools and 9 Simulink tools. MATLAB-only setups list the 5 base tools. Tool counts may change in future releases.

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

## Step 6 — Add Skills for Your Projects

The core skills from Step 4 are already registered. MathWorks also provides several additional skill groups. Review the groups and their capabilities, and decide which are relevant to your work:

- [MATLAB Agentic Toolkit skills catalog (GitHub)](https://github.com/matlab/matlab-agentic-toolkit/tree/main/skills-catalog)
- [Simulink Agentic Toolkit skills catalog (GitHub)](https://github.com/matlab/simulink-agentic-toolkit/tree/main/skills-catalog)

For best results, install only the skill groups relevant to your work. Registering many groups at once can make skill selection less reliable.

#### Create a Skills List File

Create a Markdown file, such as `my-matlab-skills.md`, that lists the skill groups you want. Use the group folder names from the links above. For example:

```markdown
# MATLAB Skill Groups

1. matlab-programming
2. matlab-data-import-and-analysis
3. signal-processing

# Simulink Skill Groups

1. simulink-modeling
2. simulink-simulation
```

#### Register the Listed Skills

You can register the skills at the user level, for all projects, or at the project level, for one project only. In the prompt below, replace `<skills-list-file>` with the path to your file, `<toolkits-folder>` with the location from [Step 2](#find-the-installed-paths), and `<user-level or project-level>` with your choice. For project-level skills, open your project folder in the agent first. Then, in your agent, run:

##### PROMPT

```text
Read the skill groups listed in <skills-list-file>.
Find each MATLAB group under <toolkits-folder>/matlab-agentic-toolkit/skills-catalog
and each Simulink group under <toolkits-folder>/simulink-agentic-toolkit/skills-catalog.
Register the skills in each group as <user-level or project-level> skills, in
.agents/skills (~/.agents/skills for user level) or the skills folder this agent
reads. Create a symlink (or a directory junction on Windows) for each skill folder
rather than copying it, so toolkit updates to these skills apply automatically.
For project-level skills, skip any skill already registered at user level.
Remove the links you made earlier for groups no longer listed in the file.
If a skill folder with the same name already exists and is not a link you made,
do not replace it; tell me instead.
Tell me what you changed so I can verify it.
```

To change which skills are registered later, update the file and run the prompt again; the prompt adds new groups and removes unlisted ones. Also run it again after a toolkit update adds, renames, or removes skills in your listed groups. If your agent does not load linked skills, see the note in [Step 4](#step-4--register-the-core-skills).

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

## Updating

MathWorks provides toolkit updates regularly, typically biweekly, so update your setup often to get the latest capabilities and fixes. To update, download the latest installer ([Step 2](#step-2--run-the-installer)) and run `install --skip-configure` again. Then restart your agent.

Skills you linked in Steps 4 and 6 point to the installed toolkits, so the linked skills update automatically. If the update adds, renames, or removes skills in your groups, or if you copied the skills instead of linking them, run the registration prompts from Steps 4 and 6 again.

### Update Without Prompts

After your first install, you can run updates without prompts, for example from a script, by adding `--non-interactive`. Replace `<matlab-root>` with your MATLAB installation folder, which `matlabroot` returns in MATLAB.

Windows (PowerShell):

```powershell
.\agentic-toolkit-installer.exe install --non-interactive --skip-configure --matlab-root="<matlab-root>"
```

Linux or macOS:

```bash
./agentic-toolkit-installer install --non-interactive --skip-configure --matlab-root="<matlab-root>"
```

> [!IMPORTANT]
> Keep `--skip-configure` when you use `--non-interactive`. Without it, the installer configures every supported agent it detects on the machine, with its default skill groups.

`--non-interactive` stops if a previous installation, from `setupAgenticToolkit` or the earlier agent-driven setup, is still on the computer, because the installer removes it only when you confirm. Do the first install interactively, as in [Step 2](#step-2--run-the-installer).

---

## Uninstall

1. Run the installer's [`uninstall` (GitHub)](https://github.com/matlab/agentic-toolkit-installer#uninstall) command to remove the toolkits, MATLAB toolboxes, and installer data:

   Windows (PowerShell):

   ```powershell
   .\agentic-toolkit-installer.exe uninstall
   ```

   Linux or macOS:

   ```bash
   ./agentic-toolkit-installer uninstall
   ```

2. Delete the `matlab` entry from your agent's MCP configuration (Step 3).
3. Delete the MATLAB and Simulink skill links from your user-level skills folder, such as `~/.agents/skills`, and from the skills folder of any project. Deleting a link does not change the toolkits.

---

## Troubleshooting

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| The MCP server reports errors, fails to start, or disconnects | A startup argument is invalid or incompatible with the session mode, or a path is wrong | Read the MATLAB MCP Server log; the error message gives its location. Your agent's MCP log may also show startup errors |
| `shareMATLABSession` is not found | MATLAB was already running when the installer added the toolbox | Restart MATLAB. If it is still missing, rerun `install --skip-configure` |
| A tool call fails with `no valid MATLAB environments found` | No shared session exists, and the server cannot find MATLAB to start one. This is common on macOS | Add `--matlab-root`, as described in [macOS: `no valid MATLAB environments found`](#macos-no-valid-matlab-environments-found). Then restart the agent |
| The agent does not see the MATLAB tools | The agent was not restarted, or the MCP server is turned off | Restart your agent. In Cursor, check that the `matlab` MCP server is enabled in Cursor Settings. For other agents, check the agent's list of MCP servers |
| The agent opens a new MATLAB session instead of using yours | Your session was not shared before the agent connected | Run `shareMATLABSession()` in your MATLAB session, then restart the agent |
| Only the 5 base tools appear; Simulink tools are missing | The `--extension-file` path is wrong, or the agent was not restarted | Check the `tools.json` path against [Find the Installed Paths](#find-the-installed-paths), then restart the agent |
| `install --non-interactive` stops because a previous installation was detected | The installer removes a previous installation only when you confirm | Run `install --skip-configure` once without `--non-interactive`, and confirm the removal. See [Update Without Prompts](#update-without-prompts) |
| The agent stopped working after an update | The installed paths changed | Run `status` and update the paths in your agent configuration |
| Skills are registered but do not trigger reliably | Too many or overlapping skill groups are registered | Reduce the registered groups, or invoke the skill by name |

For a step-by-step manual setup without the installer, or for detailed debugging, see the full *MATLAB and Simulink Agentic Setup — Setup and Verification Guide*.

---

## Known Issues and Limitations

- When both Cursor and Claude Code or Codex are installed, skills might appear twice in Cursor, because Cursor also reads `.claude/skills` and `.codex/skills`. To avoid this, turn off **Cursor Settings > Chat > Third-Party Imports > Include Third-Party Plugins, Skills, and Other Configs**. For details, see [Cursor skill directories](https://cursor.com/docs/skills#skill-directories).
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

The Agentic Toolkit Installer and the MATLAB MCP Server may collect fully anonymized usage information and send it to MathWorks. This data collection is on by default. To opt out, add `--disable-telemetry` when you run `install`. For details, see [Data Collection (GitHub)](https://github.com/matlab/agentic-toolkit-installer#data-collection) in the Agentic Toolkit Installer README.

## Security Considerations

When you use the toolkits and the MATLAB MCP Server, review and validate tool calls before you run them, and keep a human in the loop for important actions. For more information, see [Security Considerations (MCP)](https://modelcontextprotocol.io/specification/latest/server/tools#security-considerations).

## Licensing and Usage

The toolkits, the MATLAB MCP Server, and the Agentic Toolkit Installer are MathWorks software, covered by their own licenses. MCP servers are only permitted to be used with MATLAB in accordance with the MathWorks Software License Agreement, and must not be shared by multiple users.

## Contact Support

For issues with the toolkits, the MATLAB MCP Server, or the installer, see [Contact Support (GitHub)](https://github.com/matlab/agentic-toolkit-installer#contact-support) in the Agentic Toolkit Installer README.

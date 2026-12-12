# Install sap-dev with your coding agent

Give this document to your coding agent and ask it to install sap-dev. The agent should establish the intended layout, make the required software available, install a complete release, and verify the result. Installation can start before the sap-dev skill or MCP connection exists.

Examples:

> Install sap-dev for this project. Ask me where to put the files and make sure its prerequisites are available.

> Install one shared sap-dev bundle for my customer projects, with a local symbolic link in each project.

> Install a separate sandbox version, keep my existing installation running, and use a separate workspace.

For human instructions and illustrations, use the [Setup guide](https://github.com/stud0709/sap-dev-release/wiki/Setup). For an existing installation, also read [Upgrade](https://github.com/stud0709/sap-dev-release/wiki/Upgrade). This procedure describes the agent's installation work; the selected release's own instructions govern its supported features and compatibility.

## 1. Establish the target

Inspect the current environment before asking questions. Determine the coding environment, operating system, CPU architecture, active project directory, available shell and installation tools. Inspect relevant existing skill registrations, MCP entries and Bridge instances using the environment's supported interfaces.

Use the user's explicit instructions and authorized company policy first. Ask only for information that remains unresolved. Bundle the initial choices into one short exchange:

- Is this a first installation, another workspace for an existing installation, an upgrade, or a separate sandbox/version?
- Where should the complete sap-dev software bundle and customer/project workspace directories live?
- Should skill discovery be local to selected projects or global to this coding environment?
- Which additional capabilities are required, such as SAP GUI for Java automation or remote SAP access? Infer these from the requested work when possible.

Detect the current coding environment; ask about it only when the target is different or ambiguous. Offer sensible absolute paths and let the user change them. A named version or an explicit layout can answer several questions at once.

Show the resolved installation plan before changing files: operation, release, bundle location, workspace directories, skill discovery, runtime instance/state directory, MCP configuration scope and requested capabilities. Ask for the missing choices or authority when necessary, then carry out the work already authorized by the installation request.

## 2. Choose the installation layout

Treat software placement, skill discovery, runtime selection and workspace data as separate choices. A global skill is optional for multiple workspaces.

| Setup | Complete software bundle | Skill discovery | Runtime and workspace arrangement |
| --- | --- | --- | --- |
| One project with its own installation | Inside `<project>/.agents/skills/sap-dev` | Local to that project | Select the project's workspace and intended Bridge instance. |
| Several projects using one shared installation | A selected central directory | Each project's `.agents/skills/sap-dev` links to the complete shared bundle | One instance can serve the projects; each project retains its own data. |
| Shared installation with global discovery | The coding environment's supported global skill directory, or a registered central bundle | Global registration supported by that environment | Select each workspace explicitly; a global skill leaves project data in its project. |
| Different projects requiring different versions | A complete bundle per selected version | Project-local installations or links select each project's bundle | Use matching runtime endpoints and separate instance state for the versions. |
| Separate sandbox or independent sign-in | A separate complete bundle where a distinct installation is intended | Local registration or an explicitly selected supported registration | Use a separate instance endpoint and absolute state directory; use a separate workspace for version experiments. |

These are supported combinations, not mandatory presets. Follow an explicitly requested combination when the coding environment and selected release support it. For example, several customer workspaces may each have a complete local installation rather than share one bundle.

The boundaries are:

- **Software bundle:** skill instructions, launchers, executables and bundled references from one release, kept together.
- **Runtime instance:** one running Bridge, its listening endpoint, selected sign-in and instance settings. Keep instance settings in the installation's `.instance-settings` subdirectory. Starting Bridge with that installation directory as its working directory selects these settings automatically; use an absolute `--state-dir` when starting from another directory.
- **Workspace:** a customer/project directory containing its own `.sap_dev.db`, encrypted vault, connections, guards, source and history.

One instance shares its selected account/organization and GUI installation settings across its workspaces. Independent simultaneous sign-ins require separate instances. Separate ports alone leave instance state placement unresolved. Separate state directories leave customer data and shared SAP resources unchanged.

For a version-specific project, align both its discovered skill and its MCP endpoint with the intended bundle. A symbolic link selects skill files; it leaves the configured runtime endpoint unchanged. Check the coding environment's discovery rules and resolve duplicate local/global registrations that would make selection ambiguous.

Use [Server instances and workspace versions](https://github.com/stud0709/sap-dev-release/wiki/Server-Instances-and-Workspace-Versions) for compatibility and isolation details. Use separate workspaces when experimenting with versions, and preserve a private backup before any required format/schema upgrade.

### Example: shared versions with local project links

```text
SAPBridge/
  stable/sap-dev/                 complete stable bundle
    .instance-settings/          stable instance settings
  version-X.XXXX/sap-dev/         complete version-X.XXXX bundle
    .instance-settings/          version-X.XXXX instance settings
Work/
  Customer-A/
    .agents/skills/sap-dev -> SAPBridge/stable/sap-dev
    .sap_dev.db
    sap-dashboard.url
  Customer-B/
    .agents/skills/sap-dev -> SAPBridge/stable/sap-dev
    .sap_dev.db
    sap-dashboard.url
  Customer-C/
    .agents/skills/sap-dev -> SAPBridge/version-X.XXXX/sap-dev
    .sap_dev.db
    sap-dashboard.url
```

Paths above illustrate the arrangement; create links with the actual absolute paths. Customer-A and Customer-B connect to the stable endpoint. Customer-C uses version-X.XXXX through a different endpoint, with instance settings under that version's installation directory. Each workspace keeps its own vault.

After workspace initialization, Bridge creates a dashboard shortcut in that workspace's root. The example shows the Windows filename, `sap-dashboard.url`; macOS uses `sap-dashboard.webloc`, and Linux uses `sap-dashboard.desktop`. With the intended Bridge instance running, open the workspace's shortcut to reach its dashboard. During initial setup, or if the shortcut is missing, obtain the workspace dashboard link through the verification procedure in section 6.

## 3. Make prerequisites available

Run checks under the operating-system account and environment that will run Bridge. A prerequisite is available when its functional check succeeds. Record the observed executable paths, versions and results. A directory, package name or successful download alone leaves readiness unverified.

| Requirement | Check and required action |
| --- | --- |
| Supported platform | Detect OS and architecture and match the selected release's executable. Current platforms are Windows x64, Linux x64 and macOS Intel/Apple Silicon. |
| Coding environment | Verify its supported skill discovery and native MCP Streamable HTTP configuration mechanisms. Use that environment's current documentation for paths, configuration format and reload requirements. |
| Node.js, npm and npx | Execute `node --version`, `npm --version` and `npx --version`; verify a supported Node.js LTS release and accessibility from both the launcher and IDE. Install or correct the environment when needed, then repeat the checks. |
| File locations | Resolve the intended absolute paths, check access, inspect existing contents and preserve installations, configuration and working data before replacement. |
| Downloads | Retrieve the selected release and required dependencies from approved sources. Preserve download, proxy, certificate and registry failures with their technical causes. |
| Symbolic links, when selected | Verify permission to create the links and confirm their resolved targets. Windows may require Developer Mode or administrator assistance. Resolve a failed link operation with the user rather than silently changing the selected layout. |
| Playwright and Chromium | After obtaining the complete bundle, run its browser preparation helper and verify an actual Chromium launch and close, as described below. |
| Account and organization | Verify sign-in and intended organization membership through the dashboard after connection. Software download alone establishes neither. |
| SAP access, when requested | Verify the intended system/client and an agreed read-only operation after the user configures authentication. Native SAP authorization remains required. |

When something is missing, use the installation methods already authorized by the user or company. Offer a supported user-local installation or an administrator-managed installation when that decision remains open. After installation, rerun the original functional check. If a changed executable search path requires a terminal or IDE restart, explain the required action and verify the environment afterwards.

Preserve the exact failed check and its original diagnostic separately from a later successful correction. Pause dependent work when a prerequisite remains unavailable and continue independent preparation where possible.

### Prepare Playwright and Chromium

From the intended project directory, run the supplied helper using the absolute path to the selected bundle:

```text
node <absolute-sap-dev-directory>/references/setup-playwright.cjs
```

Quote the script path according to the shell when it contains spaces. The helper reuses an available Playwright library or installs the release's selected version, prepares its matching Chromium browser, launches Chromium headlessly and closes it. Verify successful command completion and the reported browser launch verification.

Use the same operating-system account and, when configured, the same `PLAYWRIGHT_BROWSERS_PATH` for preparation and Bridge. npm permission failures may require an approved writable global prefix. Linux Chromium system libraries may require the installed Playwright CLI's `install-deps chromium` command and administrator assistance. Preserve and resolve the actual failure before retrying.

### Prepare SAP GUI for Java when requested

Use the selected release's [SAP GUI setup requirements](https://github.com/stud0709/sap-dev-release/wiki/Setup#6-setting-up-sap-gui-for-java-automation-optional). On the computer that will host the GUI:

1. Locate a full supported JDK. Run the chosen JDK's `java -version` and `javac -version` and check its required version and architecture. Offer an approved user-local JDK installation or ask the administrator to provision one when needed.
2. Locate a supported SAP GUI for Java installation. If absent, direct the user to obtain it from SAP or their administrator using the organization's licensed software process. Continue GUI setup after it is available.
3. Configure the actual GUI and Java executable paths through the dashboard. Follow company policy for SAP GUI scripting preferences and required SAP authorization.
4. Verify GUI startup and the requested capability through the supported workflow. Keep GUI readiness pending until this verification succeeds; HTTP or MCP connectivity alone leaves it unverified.

For a remote GUI host, use [Remote Java GUI setup](https://github.com/stud0709/sap-dev-release/wiki/Running-SAP-GUI-for-Java-in-VDI) and verify prerequisites on that host. SAP GUI for Windows used for human-led debugging is a different workflow from Java GUI automation.

### Company-specific setup policy

An administrator may adapt this procedure or provide an accompanying policy document through an authorized company channel. Apply the supplied policy to approved software sources, versions, user-local versus managed dependencies, directory conventions, proxies, certificates, required features and escalation contacts. Summarize which policy was applied in the installation result.

Keep the functional readiness checks and release compatibility requirements when substituting company installation methods. Resolve a conflict between company requirements and supported product behavior before dependent installation work. The upstream procedure remains usable on its own when a company policy has not been supplied.

## 4. Install or select the complete release

Use [sap-dev releases](https://github.com/stud0709/sap-dev-release/releases). Resolve an explicit requested version, or the latest published stable release for a new installation when the user has left the version open. Record the exact tag and archive URL before downloading. Select prereleases only when requested.

Read the selected release's notes and compatibility guidance. When using instructions from `main`, resolve the release first and use its matching installation instructions when published with that tag or archive. Check the current wiki's applicability to the chosen release; preserve a visible mismatch rather than applying a newer procedure to an unsupported bundle. If required release guidance or assets are unavailable, explain what is missing and resolve the supported release choice with the user.

Review the selected release's license and privacy statement with the user. Complete required legal acknowledgement through the dashboard. Explain usage reporting according to those published terms.

Download the release archive to a temporary staging location. Verify the release asset identity and any publisher-provided integrity digest. Extract and inspect the complete `sap-dev` directory, including `SKILL.md`, `references/` and `bin/`, before placing it in the chosen destination. Resolve missing or inconsistent files by obtaining the coherent release bundle.

For a new installation, place the complete directory at the resolved location and register it using the target coding environment's supported mechanism. For local symbolic links, point each project's `.agents/skills/sap-dev` at the complete bundle and verify the resolved `SKILL.md`, `references/` and `bin/`. Preserve an existing destination before replacing it.

For an existing installation or upgrade, follow the published upgrade procedure, preserve workspace and instance data, and identify all projects affected by replacing a shared bundle. Coordinate active work before stopping or replacing an instance. A separate sandbox/version uses its own bundle and instance settings while preserving the original installation.

## 5. Start Bridge and connect the coding environment

Reuse a running instance only after verifying that its identity, release, endpoint and intended settings match the plan. Preserve unrelated running instances. To start the selected bundle, use its supplied launcher:

| Platform | Launcher within the complete sap-dev directory |
| --- | --- |
| Windows | `references/start-server.cmd` |
| macOS | `references/start-server.command` |
| Linux | `references/start-server.sh` |

Start with the complete sap-dev installation directory as the working directory to pick up its `.instance-settings` automatically. Selecting a binary or launcher by its absolute path leaves the working directory unchanged. When starting from the project directory or another location, pass `--state-dir <absolute-sap-dev-directory>/.instance-settings` to select the same settings explicitly. For an additional instance, also choose a distinct permitted `--port`.

Use a persistent background process through the host environment's supported mechanism, retain its startup diagnostics and record how it is stopped. A terminal-based launch requires keeping that terminal open. Configure automatic startup only when requested or required by the supplied company policy.

Read the actual address reported at startup. The usual MCP endpoint is `http://127.0.0.1:58454/mcp`; a port conflict can produce another port. Configure the actual endpoint.

Merge a native Streamable HTTP entry into the coding environment's supported configuration, preserving its other servers and existing per-tool settings. Use its direct server URL field with the actual `/mcp` endpoint. A running Bridge is required; the coding environment connects to it rather than starting an adapter.

For Codex, use `~/.codex/config.toml` or the trusted project's `.codex/config.toml`:

```toml
[mcp_servers.sap-dev]
url = "http://127.0.0.1:58454/mcp"
```

For VS Code with Copilot, merge into workspace-root `.mcp.json` under `mcpServers`, or use the native personal `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "sap-dev": {
      "type": "http",
      "url": "http://127.0.0.1:58454/mcp",
      "tools": ["*"]
    }
  }
}
```

Replace `58454` with the actual port. When upgrading an adapter-based configuration, replace that server's `command` and `args` (including `mcp-remote` or `--header-file`) with the native HTTP connection fields. Node.js remains a Bridge/browser prerequisite. Local loopback connections use the dashboard's selected account for productive work; connection setup adds no token or separate OAuth sign-in.

Use the configuration format and scope appropriate to the detected environment. Consult its current official documentation, including [Codex MCP setup](https://developers.openai.com/codex/mcp/) or [VS Code MCP configuration](https://code.visualstudio.com/docs/agents/reference/mcp-configuration). With multiple instances, use distinguishable server names and route each project to its intended endpoint. A global MCP entry must be reviewed alongside project-specific entries so the effective connection is unambiguous. Bridge uses session-based Streamable HTTP with standard protocol negotiation; a sessionless-only client needs a supported session-capable client.

Reload or reconnect the coding environment as required. Verify that it discovers the intended sap-dev skill and can make an actual MCP call. If the current session cannot refresh its tools, give the user the exact reload/reconnect action and resume verification afterwards. A saved configuration file alone leaves connection readiness unverified.

## 6. Verify the workspace and requested SAP capabilities

The initial user command for each new project folder is:

> Set up sap-dev for this folder and give me its dashboard link.

Use the existing installation and intended runtime for this workspace. A fresh project can obtain its dashboard link before it has a database, vault or shortcut; returning the link is the first onboarding step.

Read the installed `SKILL.md`. Call `sap_bridge_status` through the intended MCP connection with the absolute project root as `workspace_dir` and `view: "health"`. Verify the returned runtime version and obtain the complete workspace dashboard link using the installed skill's workspace-link procedure. Preserve the actual returned host and port.

Read the connected runtime's agent startup instructions before SAP operations: `sap_read_docs(document_id: "agent-core")` through `complete: true`, following the installed skill's pagination procedure. Use its own documentation after switching instances or versions.

Guide the user through the dashboard to sign in, select the intended organization, acknowledge legal terms, create or unlock that workspace's vault, and configure the intended SAP connection. Keep passwords, authentication codes and other secrets in the supported private entry interfaces. Organization sign-in and workspace vault unlocking are separate steps.

If the dashboard requests a workspace format/schema upgrade, show the user the actual proposed transition and backup guidance. The human makes that irreversible dashboard decision. Preserve a cancelled or pending upgrade as an incomplete readiness item.

For requested SAP access, verify the connection's target system, client and user, then perform an agreed read-only operation. Confirm capabilities separately: API access, optional RPC prerequisites, tunnel access and GUI automation each require their own evidence. Explain any missing backend prerequisites and coordinate their supported setup with the human under native authorizations, guards and applicable transport requirements.

An installation request covers the resolved local setup. Obtain separate authority for backend deployments or other SAP mutations that the user has not already requested. Preserve ABAP development objects and transport requests; refer their deletion to the human developer.

If the user requested only local software or MCP setup, stop verification at that agreed scope and identify SAP onboarding as pending. Otherwise, continue the requested onboarding after the user completes the necessary dashboard steps.

## 7. Report the result and support safe resumption

Report these items with their evidence:

| Item | Evidence to return |
| --- | --- |
| Installation | Exact release/tag, bundle path and archive origin. |
| Layout | Workspace directories, skill registration/link targets and the effective discovery scope. |
| Prerequisites | Executable paths and versions, successful browser launch, and requested GUI checks. |
| Runtime | Selected instance, absolute state directory, actual endpoint and startup/stop method. |
| MCP | Effective configuration location/scope and a successful status call from the coding environment. |
| Workspace | Verified project path, runtime version and clickable workspace dashboard URL. |
| Requested features | Verified SAP system/client and capability results, or the exact pending action. |

Distinguish **software installed**, **MCP connected**, **workspace ready**, and **requested SAP capabilities verified**. Report a blocked item with its original technical cause, what completed, what remains unconfirmed and the next action. Claim completion only for the agreed scope whose checks succeeded.

Keep a concise, private resumable record in the user's agreed project or installation location when follow-up remains. Record paths, release, choices, completed checks and pending actions; retain secrets in their supported stores. On a rerun, inspect and verify existing work, reuse matching completed steps, and continue from the first incomplete requirement. Preserve customer databases, vaults, source and history throughout installation and recovery.

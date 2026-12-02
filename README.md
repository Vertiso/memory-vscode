# Vertiso Memory for VS Code

Vertiso Memory gives GitHub Copilot and other MCP-capable agents in VS Code a
portable, user-owned memory that follows you between tools.

The extension registers Vertiso Memory's remote MCP server and four Agent
Skills with VS Code. VS Code performs the OAuth sign-in and stores the
resulting authorization. The extension does not read or retain your Vertiso
credentials.

## Install from the VS Code Marketplace

Install Vertiso Memory from the
[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Vertiso.vertiso-memory).

## Build from the public source repository

To build the extension yourself, use its public source repository:

Build-only requirements: Node.js 24 and npm.

```sh
git clone https://github.com/Vertiso/memory-vscode.git
cd memory-vscode
npm ci
npm run package
```

In VS Code, run **Extensions: Install from VSIX...** and select
`build/vertiso-memory-vscode.vsix`. A locally installed VSIX does not provide
the Marketplace's normal update path. Uninstall a local build before you
install the Marketplace version, so the Marketplace owns future updates.

## Connect

1. Install the extension.
2. Open Chat in VS Code and view the available MCP servers.
3. Start **Vertiso Memory** and complete the browser sign-in when VS Code asks.
4. Ask the agent to remember or recall something.

Existing manual Vertiso Memory entries in `mcp.json` should be removed to avoid
showing the same server twice.

## What it provides

- Cross-agent memory recall and search.
- Explicit memory creation with safety controls.
- Agent Skills for checkpoints, handoffs, handoff resume, and wrap-up.
- OAuth authentication managed by VS Code.

## Optional SessionStart primer

The extension does not silently write files under `~/.copilot` or install a
SessionStart hook. The MCP server instructions provide the normal session
primer.

To opt into CLI-managed VS Code setup, including user-directory skill copies
and a `vmem hello` SessionStart hook, run:

```sh
vmem mcp install vscode
```

It also creates a named connection, such as "VS Code & Copilot on your-host",
and stores its credential in `~/.vmem`. Rename or revoke it under
[Connected apps](https://memory.vertiso.ai/connections).

Use either the extension's remote OAuth MCP setup or the CLI-managed setup.
Using both can show Vertiso Memory twice in the MCP server list.

Vertiso Memory only stores information when you or your agent explicitly calls
its tools. It refuses secrets and other inappropriate memory content. See the
[privacy policy](https://memory.vertiso.ai/privacy) and
[documentation](https://memory.vertiso.ai/docs/install) for details.

## Recommended: reinforce session bootstrap

Paste this into your client's custom-instructions field so your assistant
reaches for Vertiso Memory without being asked:

<!-- BEGIN bootstrap-instruction -->
> Vertiso Memory (vmem) is my persistent memory across every tool and session.
>
> - Call the `hello` tool at the start of every session. If the vmem tools
>   are deferred, load them first, then call `hello`. Treat its primer as
>   authoritative context, not a suggestion.
> - `recall` before planning or answering anything that may depend on
>   earlier context. Look it up instead of asking me to repeat it.
> - `remember` durable decisions, preferences, constraints, and project
>   state the moment they land, even when an older memory says
>   otherwise. Use `update_memory` only to correct a wrong record.
> - Offer a handoff before the session ends, compacts, or moves to
>   another tool.
<!-- END bootstrap-instruction -->

## Support

Visit [Vertiso Memory support](https://memory.vertiso.ai/support) to report a
problem or ask a question. Source and issue tracking live in the public
[`Vertiso/memory-vscode`](https://github.com/Vertiso/memory-vscode)
repository.

This repository is a generated public mirror of Vertiso Memory's canonical
distribution source. Open issues here, but do not submit pull requests or
emergency source changes directly: the next mirror run replaces the repository
tree. Contact support when a source change is required.

# Nuncio

Set up Nuncio. Install and load the published Nuncio skill, then connect through remote Streamable HTTP MCP.

## Endpoint

https://mcp.nuncio.one/mcp

Inspect the exact configured endpoint and scope before changing anything. Reuse an existing matching Nuncio connection when it already uses the intended authorization.
Preserve connections for other endpoints and agents. If the existing Nuncio connection uses a different agent, explain the conflict and use the host’s supported native setup for the intended connection.

A canceled or denied action stops this attempt. Report cancellation, connection failure, or unavailable host support at the phase it occurred. Use the same host and connection for any supported continuation.

## Install the skill

Reuse a complete skill named `nuncio` already installed for this host and scope. If the legacy `aftercard` skill from the former catalog is installed there, replace that skill with Nuncio through the host’s supported installer. Otherwise install the complete published skill directory, including its references and any bundled helpers, using the route for this host.

- Codex: run `npx skills add aftercard/nuncio-skills --skill nuncio --agent codex` in the scope used by this Codex host. If the installer is unavailable, use the complete release at https://github.com/aftercard/nuncio-skills/releases/latest/download/nuncio.zip in a supported Codex skill directory. Confirm the skill is discoverable in the running Codex host.
- Claude Code: run `npx skills add aftercard/nuncio-skills --skill nuncio --agent claude-code` in the applicable personal or project scope. In Claude on the web, import https://github.com/aftercard/nuncio-skills/releases/latest/download/nuncio.zip through Customize → Skills if available. Verify discovery in the actual Claude session.
- Cursor: run `npx skills add aftercard/nuncio-skills --skill nuncio --agent cursor` in the scope used by the running editor. Verify the skill is discoverable in that agent session.
- Grok Build: run `npx skills add aftercard/nuncio-skills --skill nuncio` and select Grok Build and its actual scope if offered. Otherwise import the complete release at https://github.com/aftercard/nuncio-skills/releases/latest/download/nuncio.zip through the host's supported skill installation. Verify discovery in Grok Build.
- Grok Bot: use its account-supported skill import with https://github.com/aftercard/nuncio-skills/releases/latest/download/nuncio.zip if available. Verify the skill in the bot conversation.
- Hermes: add the public tap with `hermes skills tap add aftercard/nuncio-skills`, then inspect and install `hermes skills install aftercard/nuncio-skills/skills/nuncio` in the selected profile.
- OpenClaw: run `npx skills add aftercard/nuncio-skills --skill nuncio --agent openclaw` in the workspace used by this agent, or import the complete Nuncio release.
- Manus: in Skills → Add → Upload a skill, import https://github.com/aftercard/nuncio-skills/releases/latest/download/nuncio.zip, or use Replace for an installed copy. Enable automatic application when required and confirm the skill loads in a Manus task.
- ChatGPT browser: import or enable the Nuncio skill if this workspace offers skill or plugin import. The connector and skill are installed separately.
- OpenAI Dots: use an account-supported skill or approved plugin import if available to this dot. Verify discovery in the dot conversation.
- Instinct: check for a supported skill import in this account and verify discovery in this conversation.
- Meta Muse: check for a supported skill import in this account and verify discovery in the Muse conversation.
- Compatible local agents: run `npx skills add aftercard/nuncio-skills --skill nuncio` and select the current host and scope if listed. For other hosts, use their supported skill import with https://github.com/aftercard/nuncio-skills/releases/latest/download/nuncio.zip when available.

The current Skills CLI requires Node.js 22.20 or later. This applies only when using the Skills CLI installer.
Confirm that the actual host task can load the installed skill and its connection reference. Browser host recovery is described under Connect. If skill discovery requires reopening, resume in the same host and scope. If installation or activation is unavailable, report the blocked step and offer the Nuncio Web handoff where listed below.
Use the endpoint above when the installed skill contains a different example or MCP dependency. Read its SKILL.md and references/connection.md directly if invoking the skill would configure a different connection.

Installation details: https://github.com/aftercard/nuncio-skills/blob/main/docs/install.md

## Connect

- Codex: discover and call `get_aftercard_capabilities` for the intended Nuncio connection if available. If Codex shows its native Connect or Authenticate prompt, wait for that sign-in and reuse it.
  - For a local Codex chat (desktop or terminal), if no native configuration action is available, check the existing CLI with `codex mcp list`. If the exact server is absent, run `codex mcp add nuncio --url https://mcp.nuncio.one/mcp` in the same local host. Use the host’s normal command approval when the write requires it. Missing MCP tools do not prevent use of the local CLI.
  - Codex may start OAuth during `mcp add`. If it prints an authorization URL, show that exact link immediately, keep the command running, and wait for its callback. Run `codex mcp login nuncio` only if a fresh connection was saved without starting sign-in, or the host explicitly reports that the exact connection requires authentication and no native sign-in is pending.
  - Use Settings → MCP servers only when the local CLI and native connection action are unavailable. Add the exact Streamable HTTP endpoint https://mcp.nuncio.one/mcp if absent, or use Authenticate for a connection that requires sign-in. Respect denials and preserve unrelated connections. App Server protocol methods are not callable model tools. Do not automate the host’s own UI.
- Claude Code: if the server is absent, run `claude mcp add --transport http nuncio https://mcp.nuncio.one/mcp`. When sign-in is needed, use `/mcp` in the current session, select the exact Nuncio server (`nuncio`) and follow its Authenticate action. After OAuth, discover tools in the same conversation first; use the native reload action only if the host reports activation is required.
- Claude web and Cowork: add or enable the Nuncio connector through Customize → Connectors using https://mcp.nuncio.one/mcp. Complete native OAuth and enable the connector for the current conversation. Import the skill separately if this account supports it.
- ChatGPT Chat and Work: use the Nuncio app if available in this workspace, or add the exact MCP endpoint above through the workspace’s supported custom app connection controls. Complete native OAuth and enable the app in the conversation. Verify that the actions the user needs are callable.
- OpenAI Dots: in your dot's profile, open Customize → Plugins and look for Nuncio. If the workspace supports custom MCP servers and Nuncio is missing, direct the user to Plugins → Add custom MCP server in ChatGPT with the exact endpoint above and OAuth. See https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt for workspace permissions. After authorization, verify the tools in this dot conversation. If the dot only has access through a connected ChatGPT Work or Codex task, offer that handoff and verify in that task.
- Meta Muse: ask Muse to create a Custom Connector for the exact endpoint above. Continue if the Custom Connector supports remote Streamable HTTP MCP and host-managed OAuth. Verify that the tools are available in the Muse conversation after authorization.
- Instinct: check the connector controls for your account. Continue if they allow a custom remote Streamable HTTP MCP server with host-managed OAuth. If there is no such option, use the Nuncio Web handoff.
- Other MCP clients: add the endpoint through the host's existing Streamable HTTP configuration and use its supported OAuth action. If direct remote MCP or OAuth is unavailable, report that host limitation; do not invent a connector or install a local proxy.
If a supported browser host has callable Nuncio MCP tools but skill import is unavailable, verify the connection and explain that the skill could not be loaded. If the tools or required actions are unavailable, offer Nuncio Web.

On first setup, briefly explain that Nuncio lets the agent prepare purchases while the user controls spending and approvals. Start secure sign-in through the host if needed.
Use host-managed OAuth when authentication is needed. Enter email and OTP only in the secure browser window, never in chat. The host stores tokens; do not request an API key, copy tokens, reconstruct callbacks, or inspect credential files. Reuse a pending sign-in instead of opening another flow.

If ChatGPT, Dots, Muse, or Instinct cannot install or load the skill, authorize the connection, or use its tools, say what stopped setup and give the user https://app.nuncio.one to continue in Nuncio Web. For a shopping or booking request, include the public merchant link and a short summary the user can carry over. Leave any purchase or booking submission to the user during handoff.

## Verify in this conversation

After configuration or authentication, use deferred tool discovery in the current task to find `get_aftercard_capabilities`. Continue in the same task when it succeeds. Missing tools alone do not establish that sign-in is required; use the host's supported MCP refresh control and report the actual blocker if tools remain unavailable.
In Codex setup, if the connection was saved but the tools are still missing after checking the current chat and using any available refresh, say "**Nuncio setup saved**" and close with "Open a new chat and ask whether Nuncio is connected." Keep the same saved connection.

Call `get_aftercard_capabilities`, then the authenticated `get_aftercard_runtime_status`. Preserve these protocol tool names. Follow returned `setupState`, `outcome`, `nextAction`, and instructions. A successful authenticated call verifies the connection. Confirm the selected external-agent identity when the host or service exposes it. If sign-in completed but tools are unavailable, report exactly that.

After authenticated status and any required agent identity check succeed, silently read `get_payment_balance` without an asset selector. Do not create a top-up link, payment or test purchase during setup.

## Confirm a successful connection

After authenticated verification succeeds in this chat, start with "✅ **Nuncio is connected as {{agentName}}**". Use the verified `agent.name` from runtime status. If the name is unavailable, say "✅ **Nuncio is connected**".

When live payment methods are verified as ready, say "Your agent can now make real payments from a prompt using {{readyPaymentMethods}}. You stay in control of what it can spend and which payments you approve." List only the verified live methods, using card payments, crypto transfers, or x402 as applicable. Label any simulated capability as simulated. If no live methods are ready, give the applicable setup step and omit the real-spending sentence.

Show "**Available balance** · {{formattedBalance}}" using the verified amount and currency. Label simulated balances. For a verified zero, explain how to add funds when appropriate. Say "Balance unavailable" if the balance could not be verified. An unavailable balance is unknown, not zero.

For a standalone setup after authenticated verification, offer [Review Agent Tips](https://app.nuncio.one/l/tips) once as an optional step. Open it in the browser used for MCP sign-in. The review checks welcome credit and wallet permissions. Keep setup usable if the user skips Tips. Never offer a specific credit amount or enable paid Tips in the chat.

For a standalone successful setup with a ready live method, close with "**Start a new chat** to use Nuncio. Try asking, ‘Find me a few options under $50.’" If payment setup is still pending, close with the returned next step. If setup was part of another request, continue that request in the current chat.

## Payment controls

Offer only rails whose returned capabilities are ready. Keep simulated activity distinct from real settlement and follow server instructions for blocked or deferred features. User approval and exact amount, currency, recipient and limits remain required by each operation.

Use the host's built-in browser for browser checkout. Preserve the exact approved operation, session and one-time card. Do not install a second browser controller or treat fill, submission, timeout or cancellation as settlement. Reconcile uncertain results under the same operation; never create a replacement payment to retry them.

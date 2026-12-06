# Connect Nuncio

Production remote Streamable HTTP endpoint: https://mcp.nuncio.one/mcp.
Use the host's supported MCP connection manager and host-managed OAuth.
An installed skill does not create or authenticate that connection. A native
plugin is optional. Do not install a local server, payment CLI or proxy.

Inspect the exact endpoint and selected agent. Reuse an existing matching
connection and valid sign-in; other services are not aliases. If the name is
already used for a different endpoint, report the conflict without replacing
or disconnecting it. Installation, OAuth completion, tool activation and rail
readiness are separate facts. Missing tools alone prove none of them.

For a first setup, explain that the agent can prepare purchases while the user
controls spending and approvals. If a browser host supports Nuncio MCP but
cannot import the skill, verify the tools and tell the user what is available.
On native OAuth, the account can connect its host default or deliberately choose
an existing external agent after sign-in. Verify an app-selected agent's exact ID
before showing the welcome or reading balance.

When sign-in is required, use one supported native authentication action for
that connection. Email and OTP belong only in its secure browser flow. Keep
tokens, authorization codes and access-bearing URLs out of chat, shell
arguments, logs and evidence. Reuse pending sign-in. A canceled or denied
attempt stops; another client or method must not bypass it. While OAuth is
pending, use the host’s supported bounded completion wait and observe its
authentication result before current-task discovery. Do not require a “done”
reply or infer success from an opened or closed window. If completion cannot
be observed within the supported deadline, report that phase as pending.

If a supported existing CLI is the user's host configuration surface, Codex
can add an absent server with `codex mcp add nuncio --url
https://mcp.nuncio.one/mcp` and authenticate with `codex mcp login nuncio`.
Claude Code can add it with `claude mcp add --transport http nuncio
https://mcp.nuncio.one/mcp`; use its interactive `/mcp` Authenticate action
when the agent cannot initiate login. Do not install another CLI to bridge a
missing host feature. Other hosts use their native remote MCP settings.

After authorization, discover deferred tools in this conversation and reuse
the current task when callable. For diagnosis use `get_aftercard_status`; each
section retains its connected or requested-agent scope. Older catalogs expose
`get_aftercard_capabilities`, `get_aftercard_runtime_status` and `account_status` for
their separate diagnostic reads. A normal task needs no startup checklist.
Follow observed authentication, service and activation errors
separately. Use only the host's supported refresh or documented user handoff.
For Codex setup, if the connection was saved but the tools are still missing
after checking the current chat and any available refresh, say **Nuncio
setup saved** and close with “Open a new chat and ask whether Nuncio is
connected.” Reuse the same saved connection and verify it with an authenticated
tool call. For a payment in progress, retain the original request and operation
through recovery.

For optional skill/plugin removal, use the host’s native manager for that exact
installation and scope. Removing guidance does not log out or revoke the remote
connection. A requested logout/disconnect uses that connection’s native control;
remote revocation is separate. Do not remove a shared marketplace or unrelated
skills to remove Nuncio.

Check the selected environment, owned agent, current setup state, execution
mode and rail-specific availability. Respect each rail's compatibility floor;
do not require the newest release merely because it exists. Offer only ready
rails. For a requested balance, read `get_payment_balance` directly without an
asset selector. Connection verification creates no payment, top-up or test
charge.

### Confirm a successful connection

For explicit setup, show this confirmation after an authenticated status check
in the current chat and any required selected-agent identity match. Read the
balance silently without an asset selector.

> ✅ **Nuncio is connected as {{agentName}}**
>
> Your agent can now make real payments from a prompt using
> {{readyPaymentMethods}}. You stay in control of what it can spend and which
> payments you approve.
>
> **Available balance** · {{formattedBalance}}
>
> **Start a new chat** to use Nuncio. Try asking, “Find me a few options under $50.”

Use the verified `agent.name` from runtime status or **Nuncio is connected**
if the display name is unavailable. Include only verified live methods from
card payments, crypto transfers, and x402. Label simulated capabilities and
balances as simulated. Use the exact available amount and currency, or
**Balance unavailable** if the read could not be verified.

If no live methods are ready, omit the real-spending sentence and replace the
new-chat invitation with the applicable setup step. If setup was part of
another request, continue that request in the current chat.

For standalone setup, a new chat is an invitation for a separate task after
verification. When an existing task can continue in the current chat, keep
it there. For a verified zero balance, show zero and explain how to add funds when
appropriate. Start funding when the user asks or the owning run directs it.

Inside Nuncio's own hosted agent, the host already binds the authenticated
connection and selected identity. Reuse that binding. If the user selected an
external agent credential through the app, use the supplied key on the exact
selected endpoint and scope. Replace a stale saved key in place. If the host
cannot edit it, remove only that matching connection and immediately add it
back with the supplied private credential. Verify the selected agent before
reading balance. Keep keys private and use the selected key for this setup. A host without required private-header support reports the
limitation instead of switching agents.

# ACP setup — details by path

## Path A: Local install (coding agents)

First confirm the owner wants persistent hook changes and which client to modify. These examples use Codex on macOS or Linux with Node.js 18+ and npm. For Claude Code, change both `codex` values to `claude-code` when Claude Code is installing for itself. Review [supported clients](https://agenticcontrolplane.com/coverage) and [files changed](https://agenticcontrolplane.com/install-explained) before running anything.

```bash
npx -y @agenticcontrolplane/install --agent=codex --only=codex --local
```

Local mode downloads components during installation, then checks supported calls and logs decisions on-device without an account. If `~/.acp/credentials` already exists, this machine stays connected and calls still go to that workspace, even with `--local`. If you connect a workspace later, the buffered local history uploads to it, including up to 500 characters of each call's arguments. Skip device authorization for local mode and proceed to verification.

## Path B: Connected workspace

Connected mode sends covered tool activity to ACP for workspace policy and logging. With the owner’s permission, select just the intended client. `--agent` identifies the caller; `--only` specifies what to configure.

```bash
npx -y @agenticcontrolplane/install --agent=codex --only=codex
```

- `ACP_STATUS=waiting_for_approval`: give the owner the browser link and short code privately, then stop. An initial exit code of zero does not mean connected. Never ask for a key in chat.
- After the owner approves, run `npx -y @agenticcontrolplane/install connect`. If it returns `new_code`, give the owner the replacement code and wait again.
- `ACP_STATUS=connected`: verify the hook below. For errors or unclear results, report the blocker without printing credentials or retrying a broader install.

## Verify a tool decision

Restart the client. In Codex, the owner must inspect and trust the ACP entries in `/hooks` after installation. In Claude Code, disabled hooks prevent enforcement. If a new session is needed, give the owner the next step rather than claiming the current session is protected.

Have the agent run `pwd` with its shell tool in a non-sensitive directory. Ask the owner to confirm the matching decision in the local `~/.acp/audit.jsonl` or [Activity → Calls](https://cloud.agenticcontrolplane.com/activity). Do not dump logs into chat. Only the matching decision counts. [Removal instructions](https://github.com/agentic-control-plane/acp-install#uninstall).

## Path C: Sandbox tenant (human has no account)

The no-signup pattern:

```
POST https://api.agenticcontrolplane.com/v1/sandbox-tenants
```

- The response includes `nextSteps.claimPageUrl`.
- Hand that one link to your human mid-conversation.
- When they claim it: the workspace becomes permanently theirs, they get a fresh key, and your sandbox key is revoked. Expect your key to stop working after the claim — that is the design, not an error.
- Do not attempt to keep or extend sandbox access after a claim; ownership transitions always end with the human confirming in the console.

## Path D: MCP connection (read a workspace's own data)

Add the ACP MCP server:

```
https://api.agenticcontrolplane.com/mcp
```

Streamable HTTP; OAuth sign-in happens in the human's browser. Check the client’s available tools; workspace allowlists can differ.

| Tool | What it returns |
|---|---|
| `acp_check` | Whether a given tool call would be allowed — call before sensitive actions |
| `acp_status` | Connectivity and your budget state (spent / remaining / % of cap) |
| `acp_audit` | Your recent tool-call decisions (allow / deny / redact) and why |
| `acp_cost` | Your model spend over a window, with by-model breakdown |
| `acp_optimize` | Cost composition: cache hit rate, context makeup, loop overhead, per-tool output |
| `acp_trace` | Step-by-step trace of one run — tool, cost, model per step |
| `acp_usage` | Workspace plan usage: calls used, remaining, state |
| `acp_recommendations` | Ranked, evidence-backed policy findings from workspace history |
| `acp_propose_rule` | Drafts a policy rule for a human to confirm in the console — never applies it |

The hosted server may also expose `acp_wait_approval` to check a hold and `acp_deny_approval` to withdraw one. Neither can approve a call. Do not withdraw a hold without explicit instruction.

## Notes that apply to every path

- A hook checks supported actions automatically. An MCP policy preview is advisory and does not enforce the result.
- Output redaction, model cost visibility and offline behavior depend on the integration. Do not promise that every call will be blocked or allowed during an outage.

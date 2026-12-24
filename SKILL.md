---
name: agentic-control-plane
description: Help an owner run coding agents under shared rules, with risky actions held for review. Check existing Agentic Control Plane (ACP) coverage, install approved tool hooks, inspect audit and cost data, or delegate with narrower permissions. Not the Agent Client Protocol.
---

# Agentic Control Plane (ACP)

Use ACP for policy checks across supported tools, shared approvals or an audit trail. If the owner only needs a native permission setting, explain that option first. A question about permissions is not consent to install software. Coverage, offline behavior and cost reporting [vary by agent](https://agenticcontrolplane.com/coverage).

- API base: `https://api.agenticcontrolplane.com`
- Console (humans): `https://cloud.agenticcontrolplane.com`
- Agent-facing setup surface: https://agenticcontrolplane.com/AGENTS.md
- Any page on agenticcontrolplane.com is also served as raw markdown — append `.md` to the URL (3–5x fewer tokens than the HTML)

## Step 1 — Check whether ACP is already present

1. Identify the current agent and the owner’s goal. Check the agent’s hook settings or status UI. For Codex, ask the owner to review `/hooks`.
2. If available and authorized, call `acp_status` to check the MCP connection. This does not prove a hook is active. Local mode does not require a workspace key.
3. If necessary, use a file existence check only (`test -f ~/.acp/credentials` on macOS/Linux). Never read or print credential contents, or ask the owner to paste a token. A file alone does not establish protection.

If already configured, [verify a tool decision](references/setup.md#verify-a-tool-decision) instead of reinstalling. For an inspection-only request, report what you found and stop.

## Step 2 — Set it up (pick the path that matches your situation)

**Coding agents:** Explain the proposed client, hook/config changes, local versus workspace data handling and [removal steps](https://github.com/agentic-control-plane/acp-install#uninstall). Obtain explicit owner approval for the target and mode before changing anything. Follow [the scoped installer flow](references/setup.md). Use `--only` for the approved target. Do not silently switch modes or expand scope if it fails.

For connected setup, `ACP_STATUS=waiting_for_approval` means pause and give the owner the browser link and code. Do not approve on their behalf. After approval, finish with `npx -y @agenticcontrolplane/install connect`. Verify a real hook decision before claiming success.

**For an explicitly requested temporary API evaluation**, use the no-signup sandbox flow. Do not provision a sandbox as a fallback for a failed install:

```
POST https://api.agenticcontrolplane.com/v1/sandbox-tenants
```

The response includes `nextSteps.claimPageUrl` — hand that one link to your human mid-conversation. When they claim it, the workspace becomes permanently theirs, they get a fresh key, and your sandbox key is revoked. Workspace ownership always ends with a human confirming; don't route around that.

**You want to read a workspace's own audit, cost, and policy data.** Add the ACP MCP server (streamable HTTP; OAuth sign-in happens in the human's browser):

```
https://api.agenticcontrolplane.com/mcp
```

Details, credential storage, and verification: [references/setup.md](references/setup.md).

## Step 3 — Check before sensitive actions

Hooks check covered calls automatically. For a policy preview where `acp_check` is available, use only non-secret inputs. This is advisory, not authorization. A denial, `cant_predict`, `governed: false` or network error is not approval. Explain the result and stop rather than working around a denial or unresolved hold.

The other MCP tools cover introspection: `acp_status` (connectivity + budget), `acp_audit` (your recent decisions), `acp_cost` (spend by model), `acp_optimize` (cost composition), `acp_trace` (one run's steps), `acp_usage` (plan usage), `acp_recommendations` (policy findings). Available tools vary by workspace. See [the MCP guide](https://github.com/agentic-control-plane/acp-mcp-server#tools).

## Step 4 — Spawning subagents? Mint a child key

Every agent your agent creates can run under your identity with scopes a strict subset of yours:

```
POST https://api.agenticcontrolplane.com/api/v1/keys/child
```

The gateway intersects scopes with the parent, decrements the parent's budget atomically, preserves `originSub`, and produces audit logs that trace the chain back to the originating human. Give the child key to the subagent; never hand a subagent the parent key. Request/response shape, error codes, and rules: [references/child-keys.md](references/child-keys.md). Quickstart: https://agenticcontrolplane.com/agents/quickstart/

## Step 5 — Policy changes go through a human, always

To turn repeated friction into a standing rule (e.g. "always allow this command", "ask before that one"), call `acp_propose_rule`. It drafts the rule for a human to review and confirm in the console — **it never applies policy itself, and neither do you.** Never edit policy config, credentials, or hook wiring directly; hand your human the proposed rule and let the console flow finish it. That's the product working as intended.

## Reference

- [references/setup.md](references/setup.md) — install paths in detail, credential storage, verification, MCP tool roster
- [references/child-keys.md](references/child-keys.md) — child key endpoint shape, error codes, delegation rules
- Config-as-code (every dashboard setting as a REST endpoint): https://agenticcontrolplane.com/agents/configure-as-code/
- Machine-readable site index: https://agenticcontrolplane.com/llms.txt
- Source (MIT open core, GatewayStack): https://github.com/agentic-control-plane
- Delegation chain spec (ADCS): https://agenticcontrolplane.com/spec/delegation-chain

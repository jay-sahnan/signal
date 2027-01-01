# Driving Signal from MCP clients

Signal exposes its agent tools over MCP at `https://<your-app>/api/mcp/mcp`.
Sign in once in the browser; from then on your coding agent calls the same
tools the web chat uses, scoped to your account.

## Connect

    claude mcp add --transport http signal https://<your-app>/api/mcp/mcp
    codex mcp add signal --url https://<your-app>/api/mcp/mcp

Your client opens Clerk's sign-in page. Approve, and you are done.

## OpenClaw (read-only starting point)

On a trusted, single-user OpenClaw Gateway with HTTP MCP and OAuth support,
start with an explicit allowlist of campaign inspection tools:

```bash
openclaw mcp add signal --url 'https://<your-app>/api/mcp/mcp' --transport streamable-http --auth oauth --include 'listCampaigns,getCampaign'
openclaw mcp login signal
```

Replace `<your-app>` with your Signal host and complete the operator setup below before signing in. See [OpenClaw's MCP documentation](https://docs.openclaw.ai/cli/mcp/registry).
Ask the agent to list your campaigns or inspect a specific campaign. This filter
limits tools in the client; it is not a server-side authorization boundary. Do
not share the authenticated Gateway with users who should not see your data.

## Operator setup (once per instance)

1. Supabase Dashboard: Settings: JWT Keys: **Legacy JWT Secret** tab: copy the secret into `SUPABASE_JWT_SECRET`.
   If your project has rotated to an asymmetric signing key, the legacy HS256 secret
   shows under "Previously used keys". It still verifies tokens: leave it there and do
   NOT revoke it, or every MCP call will be rejected by RLS.
2. Clerk Dashboard: OAuth Applications: enable **Dynamic client registration**.
3. Deploy. No migration.

## Revoking access

Clerk Dashboard: Users: pick the user: OAuth authorizations.

## What is exposed

Every tool in the web chat, including sending and deleting. The daily send
cap, kill switch and ownership checks apply exactly as in the browser.

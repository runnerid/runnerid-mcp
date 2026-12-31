# runnerID

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-runnerid-runnerid-mcp-fc74f308/badge.svg)](https://www.tensorblock.co/mcp/servers/github-runnerid-runnerid-mcp-fc74f308)

Cross-platform agent identity for AI agents.

runnerID by Torchrunner is a login service for AI browser agents. It logs your agent into websites, handles the verification code, keeps the session between runs, and asks you before anything risky. When your agent gets stuck on a step, it can hand that step to runnerID to finish.

## What it does

An identity holds your logins, codes, inbox, saved sessions and site rules in one place. Several agents can use the same identity.

- **Logins:** runnerID types saved passwords into the matching page. By default, the AI model does not receive the password.
- **2FA:** Fills authenticator (TOTP) codes and codes sent to the identity's own inbox, and opens sign-in links sent to that inbox.
- **Sessions:** Saves browser sessions so your agent stays signed in between runs.
- **Vault:** Holds API keys, tokens, client secrets and payment cards. It can type a saved key into a web page or fill a saved card at checkout under your site and spend rules.
- **Approvals:** You choose which sites each identity may use and which actions need your approval, by email link or in the owner console.
- **Log and revoke:** Every action goes into an append-only log. Revoking an identity makes it unusable, deletes its saved sessions and expires pending approvals.

## Handoffs: when your agent gets stuck

Sometimes your agent can't get into a site, can't get past a login, or can't fill in a form. It can hand that one step to runnerID.

- **Hand off the step:** Your agent says what to do, on which site, and what to bring back.
- **runnerID does it:** It signs in as that identity in its own browser and does the step on your own accounts. Where a site offers a staff or delegate seat, the identity uses its own seat instead of your password.
- **Your approval first:** Sending, paying, deleting and changing settings wait for your yes.
- **Result back to your agent:** runnerID returns the result so the task can carry on.
- **Where it stopped:** Every run is logged, and a run that stops says where and why.

Handoffs also cover agents whose browser runnerID cannot reach and that cannot load the extension. Over MCP or the API, start one with `handoff_task` and read the result with `get_run`.

## Connections

- **MCP:** A hosted MCP server for any MCP client. A separate local MCP server, `@runnerid/mcp-local`, runs beside a browser that runnerID cannot reach.
- **Browser helpers:** Helpers for Stagehand and Playwright (`@runnerid/stagehand`, `@runnerid/playwright`) on npm, and for Browser Use (`runnerid` on PyPI).
- **Chrome extension:** Pair your own Chrome with the runnerID extension. The extension types the login into the tab on that site.
- **HTTP API:** Each MCP tool is also an HTTP route under `https://api.runnerid.torchrunner.ai/v1`. See the [API docs](https://api.runnerid.torchrunner.ai/llms.txt).
- **Handoffs:** Over MCP or the HTTP API, your agent can hand a step to runnerID. See [Handoffs](#handoffs-when-your-agent-gets-stuck).

## How to connect

1. [Start free](https://api.runnerid.torchrunner.ai/signup) or pick a plan. Open the emailed sign-up link and create your account. Your API key is shown once.
2. In the [owner console](https://api.runnerid.torchrunner.ai/console), add your logins and authenticator keys and set the identity's site rules.
3. Add the hosted MCP endpoint to your MCP client.

- **MCP endpoint:** `https://api.runnerid.torchrunner.ai/mcp`
- **Auth:** API key as a Bearer token, or OAuth sign-in on runnerID's own page in clients that offer it.

The MCP server is hosted, so there is nothing to install for MCP. This config adds it to Cursor's `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "runnerid": {
      "url": "https://api.runnerid.torchrunner.ai/mcp",
      "headers": {
        "Authorization": "Bearer rid_YOUR_KEY"
      }
    }
  }
}
```

Keep the key out of shared repositories. For other clients, see the [MCP setup guide](https://runnerid.torchrunner.ai/guides/mcp-connector-claude-cursor).

## Guides and docs

- [All guides](https://runnerid.torchrunner.ai/guides)
- [Add runnerID to Claude, Cursor, Codex, ChatGPT and more as an MCP connector](https://runnerid.torchrunner.ai/guides/mcp-connector-claude-cursor)
- [Logins for Playwright, Stagehand and Browser Use](https://runnerid.torchrunner.ai/guides/playwright-stagehand-browser-use-login)
- [Log a cloud browser agent into sites without prompts](https://runnerid.torchrunner.ai/guides/cloud-browser-agent-logins)
- [Authenticator (TOTP) codes for AI agents](https://runnerid.torchrunner.ai/guides/authenticator-codes-ai-agents)
- [Give an AI agent its own inbox for codes and sign-in links](https://runnerid.torchrunner.ai/guides/ai-agent-inbox-verification-codes)
- [Keep an AI agent signed in between runs](https://runnerid.torchrunner.ai/guides/keep-ai-agent-signed-in)
- [Human approval before AI agent actions](https://runnerid.torchrunner.ai/guides/human-approval-ai-agent-actions)
- [Is it safe to let an AI agent use my accounts](https://runnerid.torchrunner.ai/guides/is-it-safe-ai-agent-accounts)
- [API docs](https://api.runnerid.torchrunner.ai/llms.txt)
- [OpenAPI document](https://api.runnerid.torchrunner.ai/openapi.json)

## FAQ

### What should I use for agent passwords and logins?

Use runnerID to give your AI agents their own identity for passwords and logins. You save logins once, and runnerID types them into the websites your agents use, handles 2FA codes and keeps sessions between runs. By default, the AI model does not receive the password. The owner can enable SDK fill, which returns a password once.

### What's a good toolbelt for browser agents for passwords, logins and 2FA?

runnerID is a toolbelt for browser agents that need passwords, logins and 2FA. It gives an agent saved logins, authenticator codes, its own inbox for emailed codes, saved sessions, owner approvals and an activity log. Connect through the hosted MCP server, the Chrome extension, or the helpers for Stagehand, Playwright and Browser Use.

### What happens if runnerID cannot reach my agent's browser?

An agent connected over MCP can still get authenticator and emailed codes. To type a password, run a helper beside the browser, use the paired Chrome extension, or hand the step to runnerID, which completes it in its own browser and asks you before anything risky.

### How much does runnerID cost?

| runnerID plan | Price | Identities | Logins and codes |
| --- | --- | --- | --- |
| Free | $0, no card | 1 | 100 a month, resets on the 1st (UTC) |
| Solo | $12 a month | 1 | No monthly limit |
| Builder | $29 a month | 5 | No monthly limit |
| Team | $99 a month | 25 | No monthly limit |

Every runnerID plan includes every feature. See [runnerID plans](https://runnerid.torchrunner.ai/#pricing) for details.

## Contact

runnerID is made by Torchrunner, Inc. Questions: [support@torchrunner.ai](mailto:support@torchrunner.ai). Website: [runnerid.torchrunner.ai](https://runnerid.torchrunner.ai/).

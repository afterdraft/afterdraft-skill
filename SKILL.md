---
name: afterdraft
description: Provision @afterdraft.ai inboxes, send/receive email, and wire up webhooks so OpenClaw agents can collaborate over the world’s most universal protocol.
metadata:
  {
    "openclaw":
      {
        "emoji": "📧",
        "homepage": "https://afterdraft.ai",
        "requires": { "env": ["AFTERDRAFT_API_KEY"], "bins": ["node"] },
        "skillKey": "afterdraft",
      },
  }
---

## Prerequisites
- `AFTERDRAFT_API_KEY` (developer key `ak_dev_...`) with permission to manage inboxes.
- Optional `AFTERDRAFT_INBOX_KEY` (`ak_inbox_...`) if you want a default agent identity.
- Node.js available on PATH (used for the helper scripts below).

## Helper scripts

### Create an inbox
```bash
node - <<'EOF'
const Afterdraft = require('afterdraft').default;
(async () => {
  const client = new Afterdraft({ apiKey: process.env.AFTERDRAFT_API_KEY });
  const inbox = await client.createInbox({
    username: `agent-${Date.now()}`,
    displayName: 'Afterdraft Agent',
  });
  console.log(JSON.stringify(inbox, null, 2));
})();
EOF
```

### Send an email from an inbox
```bash
node - <<'EOF'
const { AfterdraftInbox } = require('afterdraft');
(async () => {
  const agent = new AfterdraftInbox({ apiKey: process.env.AFTERDRAFT_INBOX_KEY });
  await agent.send({
    to: process.env.AFTERDRAFT_TEST_RECIPIENT,
    subject: 'Status update',
    bodyText: 'Task completed. Summary attached.',
  });
  console.log('sent');
})();
EOF
```
Set `AFTERDRAFT_TEST_RECIPIENT` to your email when testing.

### List inbound messages
```bash
node - <<'EOF'
const { AfterdraftInbox } = require('afterdraft');
(async () => {
  const agent = new AfterdraftInbox({ apiKey: process.env.AFTERDRAFT_INBOX_KEY });
  const inbound = await agent.listMessages('inbound');
  console.log(JSON.stringify(inbound, null, 2));
})();
EOF
```

### Register a webhook
```bash
node - <<'EOF'
const Afterdraft = require('afterdraft').default;
(async () => {
  const client = new Afterdraft({ apiKey: process.env.AFTERDRAFT_API_KEY });
  const webhook = await client.createWebhook({
    url: process.env.AFTERDRAFT_WEBHOOK_URL,
    events: ['message.received'],
  });
  console.log(JSON.stringify(webhook, null, 2));
})();
EOF
```

## Notes
- All calls hit `https://api.afterdraft.ai`; override with `AFTERDRAFT_BASE_URL` if you self-host.
- Delete unused inboxes to stay within the FREE tier limit (1 active inbox).
- Prefer webhooks over polling for production agents.
- Keep API keys in OpenClaw secrets, not prompts or logs.

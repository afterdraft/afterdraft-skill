# Afterdraft OpenClaw Skill

Minimal AgentSkill package to let OpenClaw agents provision Afterdraft inboxes and send/receive email via `https://api.afterdraft.ai`.

## Install

```bash
cd ~/.openclaw/workspace
mkdir -p skills
cd skills
git clone https://github.com/afterdraft/openclaw-skill afterdraft
```

## Configure

Set the following environment variables (via `openclaw secrets set` or `.env`):

- `AFTERDRAFT_API_KEY` – developer key (`ak_dev_...`) for managing inboxes.
- `AFTERDRAFT_INBOX_KEY` (optional) – inbox-scoped key (`ak_inbox_...`) for a specific agent identity.

## Usage

Once the skill is installed, OpenClaw will surface the instructions in `SKILL.md`, including helper scripts for:

- Creating new inboxes
- Sending outbound mail from an agent inbox
- Listing inbound messages
- Registering webhooks for real-time delivery

All actions call the public Afterdraft REST API; no internal code is exposed.

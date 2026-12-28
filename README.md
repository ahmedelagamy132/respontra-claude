# Respontra for Claude

Use Claude to search your Respontra inbox, find customers waiting for a reply, draft social posts and compare performance. The `inbox-brief` skill summarizes conversations that need a human reply. Outgoing replies, scheduling and publishing require your approval in Respontra.

## Connect

Sign in with your Respontra account and choose one workspace and its permissions. Start by asking Claude which workspace it is connected to. In Respontra, use **Connect to your agent** in the top bar to see recent activity or disconnect.

## Data handling

The plugin connects over HTTPS to `https://respontra.app/mcp`. When Claude uses a tool, it sends the tool arguments and a Respontra-issued OAuth access token to Respontra. Depending on the permissions you grant, results returned to Claude may include customer names, phone numbers, conversation content, post drafts, social account details and analytics. Drafting a reply or a post sends the proposed text to Respontra for storage. Review links open in Respontra and require sign-in. Respontra records the tool name, target, time and outcome for connection activity.

The package contains a remote server configuration and a text skill. It has no executable hooks, local MCP process or package launcher.

[Privacy policy](https://respontra.app/en/privacy) · [Terms of service](https://respontra.app/en/terms) · [Support](https://respontra.app/en/help)

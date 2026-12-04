---
name: sealgate-gateway
description: Access data integrations - email, Slack, GitHub, calendars, files, CRMs, and any other external tools - through the SealGate gateway MCP server. Also use whenever the user asks about their messages, chats, or DMs on WhatsApp, Telegram, Signal, iMessage, LinkedIn, X (Twitter), Instagram, Messenger, Discord, or LINE.
---

# Use the Sealgate gateway

Whenever you access a data integration (email, Slack, GitHub, calendars, files,
CRMs, or any other external tool), use the tools exposed by the `sealgate` MCP
server so every call is monitored and policy-checked. If an integration you need
is not available through the gateway, say so instead of connecting to it
directly.

## Messaging

If the `sealgate` MCP server exposes Beeper tools, use them whenever the user
asks about personal or social messages, chats, or DMs on WhatsApp, Signal,
Telegram, iMessage, LinkedIn, X (Twitter), Instagram, Messenger, Discord, LINE,
or any similar network. Use the read tools (for example `beeper_search_messages`,
`beeper_search_chats`, `beeper_get_chat`) to answer questions. Call
`beeper_send_message` only when the user explicitly asks you to send a message.
Those networks are all bridged through Beeper behind the gateway, so never try
to reach any of them directly. Sending a message is a SECRET action and needs
approval, so expect a prompt before a send goes out. If no Beeper tools are
present, tell the user the messaging connector is not set up.

## Not connected

If the `sealgate` MCP server is not connected at all, point the user to
https://dashboard.sealgate.ai to connect it.

Docs: https://docs.sealgate.ai

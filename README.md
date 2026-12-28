# ZuvoSign for Claude Code

Send PDFs for e-signature from Claude Code, see who has signed, send reminders, get the signed PDF and check the
signatures in any PDF, with your own ZuvoSign account. The plugin adds the ZuvoSign MCP server
(`https://api.zuvosign.com/mcp`) and a skill that tells Claude when and how to use it.

ZuvoSign gives solo businesses and freelancers free unlimited eSign (fair use applies), and gives developers an
eSignature API. The Free plan costs $0 and needs no card.

## Install

```text
/plugin marketplace add zuvosign/claude-plugin
/plugin install zuvosign@zuvosign
```

Then type `/mcp`, choose zuvosign and sign in. A ZuvoSign page opens; sign in and choose Allow. You can remove the
connection at any time in ZuvoSign under Settings, Connected apps.

Without the plugin, the server alone: `claude mcp add --transport http zuvosign https://api.zuvosign.com/mcp`

## What it can do

Send a PDF to one or more people to sign, send a saved template, say who has signed, send a reminder, cancel a
request, give links to the signed PDF and its certificate of completion, and check the digital signatures in a PDF.
Sending is a separate step: Claude shows you what will be sent and asks first.

## More

- Guide: https://zuvosign.com/integrations/ai-assistants
- Privacy: https://zuvosign.com/legal/privacy
- Terms: https://zuvosign.com/legal/terms
- Support: https://zuvosign.com/contact

Signatures are simple electronic signatures with an audit trail and the ZuvoSign seal.

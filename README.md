# MartechDB for Claude

Find which marketing tools publish an official MCP server and connect them to Claude. MartechDB lists only servers published by the vendors themselves, checks each one daily, and scores how ready each vendor is for AI agents.

Ask Claude things like:

- "Does HubSpot have an official MCP server, and how do I connect it?"
- "Which marketing tools can send an SMS from Claude?"
- "What are the alternatives to Mailchimp with a hosted MCP server I can sign in to myself?"
- "What changed in marketing tools' MCP servers this week?"

## What you need

Nothing. MartechDB is free and needs no account or sign-in.

## What's inside

- `.mcp.json` connects to MartechDB's read-only MCP server at `https://martechdb.com/mcp`.
- `skills/martechdb` tells Claude when to use MartechDB, which tool to call for each kind of question, and which servers to recommend.

The plugin runs no code on your machine and stores nothing. Claude sends only your search terms, such as a tool's domain or a job to be done, to martechdb.com. MartechDB asks for no personal data and doesn't keep a record of your searches.

## Links

- Website: https://martechdb.com/
- How to connect MartechDB to Claude, ChatGPT and other clients: https://martechdb.com/#connect
- How vendors are scored: https://martechdb.com/methodology
- Privacy policy: https://martechdb.com/privacy
- Terms of use: https://martechdb.com/terms
- Support: support@martechdb.com

## Licence

MIT. See [LICENSE](LICENSE).

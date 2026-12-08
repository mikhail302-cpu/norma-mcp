<p align="center"><img src="assets/norma-icon-512.png" width="96" alt="Norma MCP"></p>

# Norma MCP (short English version)

**A legal research connector for your AI assistant.** Norma MCP is a paid remote [MCP](https://modelcontextprotocol.io) server that gives AI apps (Claude, ChatGPT, Gemini, Cursor, Codex and other MCP clients) access to **Russian** legislation and court practice. The assistant reads the exact text of a norm or court act in the edition valid on a given date and cites it with a link, instead of answering from memory.

- Website, plans and sign-in: https://normamcp.ru (the service interface is in Russian)
- Connector URL: `https://connector.normamcp.ru/mcp` (Streamable HTTP, OAuth sign-in by email)
- Free trial: 7 days from the first sign-in. Paid plan: 1,000 RUB per 30 days, up to three connections per subscription, unlimited tool calls, no auto-renewal (see the site for current terms).

## What it does

- Reads codes, federal laws and subordinate acts, including historical editions on a chosen date.
- Searches court practice of the constitutional, supreme, cassation and district arbitration courts, with filters and procedural outcome of each act, and links to the acts.
- Covers explanations of the supreme courts and agency letters.
- Checks a finished text: do the cited norms exist and apply on a date, are quoted passages exact.
- Search combines meaning-based (embedding) and keyword retrieval, with neural reranking of results.
- Query text is not stored in Norma MCP logs or databases (per the site's privacy policy).

## Quick start

1. Sign up at https://normamcp.ru (email only).
2. Add a custom MCP connector with the URL above, auth: OAuth. See [docs](docs/).
3. Test: *"Use Norma MCP and quote paragraph 1 of Article 196 of the Civil Code of the Russian Federation with a source link."*

## Notes

- Information tool, not legal advice. The AI draws the conclusions; verify them.
- Russian law only; questions and answers work best in Russian.
- Documentation in this repository: CC BY 4.0. The service itself is proprietary; no server code is published here.
- Contact: normamcp@mail.ru

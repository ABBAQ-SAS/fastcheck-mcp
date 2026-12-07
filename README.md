# FastCheck MCP — Le coût des promesses

[![mcptry](https://mcptry.com/badge/fr.coutdespromesses/fastcheck)](https://mcptry.com/servers/fr.coutdespromesses/fastcheck)

Public, read-only MCP server that checks figures quoted in French public debate (speeches, debates, notes, transcripts) against official values from cards verified on primary sources (Insee, Eurostat, Banque de France, ECB…).

**Endpoint:** `https://coutdespromesses.fr/mcp` (Streamable HTTP, no key, no account)

- Setup guide (FR): https://coutdespromesses.fr/fastcheck/agents
- Setup guide (EN): https://coutdespromesses.fr/en/connect
- Agent card: https://coutdespromesses.fr/agents/fastcheck.md

## Quick start

```bash
claude mcp add --transport http fastcheck https://coutdespromesses.fr/mcp
```

stdio-only clients:

```json
{ "mcpServers": { "fastcheck": { "command": "npx", "args": ["-y", "mcp-remote", "https://coutdespromesses.fr/mcp"] } } }
```

## Tools

| Tool | Use |
|---|---|
| `fastcheck_verifier_chiffre` | Check one sentence with a figure (French) |
| `fastcheck_verifier_document` | Check every figure in a document (50,000 characters max) |
| `fastcheck_lire_carte` / `fastcheck_lister_cartes` | Read / list published cards |
| `fastcheck_lire_source` | Read a primary source |
| `fastcheck_lister_corrections` | Published corrections |
| `fastcheck_ping` | Connection test |

All tools are read-only (`readOnlyHint: true`).

## The one rule

**“No data” (`pas_de_donnee`) does not mean “false”.** FastCheck only compares figures covered by its published cards. A card's verdict applies to the claim the card judges, not to your sentence.

## Limits

300 calls per hour per IP, including 30 document checks. Beta service.

---

# FastCheck MCP (français)

Serveur MCP public, en lecture seule, qui compare les chiffres cités dans le débat public français aux valeurs officielles. Adresse : `https://coutdespromesses.fr/mcp`. Guide : https://coutdespromesses.fr/fastcheck/agents. « Pas de donnée » ne veut pas dire « faux ».

Éditeur : ABBAQ SAS — contact@coutdespromesses.fr

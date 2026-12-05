# Vault Radar

**Vault Radar is a persistent work memory for AI assistants, controlled by the person whose work it records.** It is built for independent professionals and small teams who manage ongoing client relationships and don't want promises, decisions, or follow-ups to disappear into separate chat histories.

Vault keeps people, organisations, commitments, appointments, documents, and facts in a shared workspace. Connect Claude, ChatGPT, or a local model through an MCP-compatible client so the assistant can read or update that workspace. Switching assistants doesn't mean starting from an empty chat.

**In daily use since mid-2026. Hosted in the EU.** [Request an invite](https://vault-radar.it/richiedi).

## Architecture

| Layer | Technology |
| --- | --- |
| Web application | Next.js, React, and TypeScript |
| Persistent storage | PostgreSQL, with Supabase and Drizzle ORM |
| Assistant integration | MCP server with OAuth |

- **Controlled access.** Workspaces are isolated at the database level. Each assistant gets its own revocable grant: read-only or read-and-write.
- **Facts and inferences stay separate.** A model's inference is held as a proposal until the person confirms or declines it.
- **Provenance and revision history.** Changes record their source and, when applicable, which connected assistant made them. Corrections retain the previous version, and an assistant cannot permanently delete records.
- **User control.** The web app lets the person review and correct what's stored, resolve proposals, and revoke an assistant's access.

## Example workflow

*Fictional example.* After a meeting with Northstar Studio, you tell your assistant: “I promised to send a revised proposal by Friday.” That commitment can be stored against the client. Before your next call, another connected assistant can retrieve it and tell you what's still open. If the second assistant infers a new deadline from a note, Vault keeps it as a proposal until you confirm it.

## Product demo

[![Vault Radar product showreel](https://vault-radar.it/sito/v1/vault-showreel-poster.jpg)](https://vault-radar.it/sito/v1/vault-showreel.mp4)

[Watch the official Vault Radar showreel](https://vault-radar.it/sito/v1/vault-showreel.mp4). No sign-in required. The people and companies shown are part of the demo dataset.

Prefer a quick walkthrough? These three illustrations use fictional data:

1. [Record a commitment](docs/demo/01-record.svg)
2. [Retrieve it from another assistant](docs/demo/02-retrieve.svg)
3. [Review a proposed change](docs/demo/03-review.svg)

## Further reading

Vault was built independently and is not an implementation of the Human Context Protocol. The [comparison with HCP 2.0 draft 3](docs/hcp-draft-3-comparison.md) documents how the two approaches overlap and where they differ.

This repository contains documentation, not the application source code or customer data.

**Sandro Vespucci · Azeon · Lecce, Italy**  
[Vault Radar](https://vault-radar.it)

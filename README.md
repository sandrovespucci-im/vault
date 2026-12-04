# Vault

Vault is a work memory for AI assistants that the person, not the assistant, owns.

It keeps the people, organisations, commitments, appointments, documents and facts of someone's working life in one place, and lets the assistants that person already uses (Claude, ChatGPT, a local model) read and add to it over the Model Context Protocol. The person sees what is held, where each item came from, and decides what a machine's guess becomes.

This repository holds the design and the evidence. The code is not published here.

- Site: https://vault-radar.it (invite only)
- Author: Sandro Vespucci, Azeon, Lecce, Italy

## Why this repository exists

Work on person-governed AI memory has moved from reports to specifications, in particular the [Human Context Protocol](https://github.com/loyalagents/hcp-spec) (HCP) from the Loyal Agents initiative. Vault was built independently, for daily work, and turns out to have made many of the same choices. It also made some different ones. Both are worth writing down by someone who runs such a system rather than designs one on paper.

## What is here

| Document | Content |
|---|---|
| [Comparison with HCP 2.0 draft 3](docs/hcp-draft-3-comparison.md) | Section by section: where Vault already behaves as the draft requires, where it does not, and what the draft does not yet cover |

A fuller description of the mechanisms and of the MCP interface is available on request to people working on these specifications.

Usage figures (how often the system's proposals are accepted or declined, how long decisions stay open, how often people correct what is stored) will be added as a monthly report.

## What Vault is, in brief

- **One workspace per person or small team**, isolated from the others at the database level.
- **A person-facing app** where everything held can be read, corrected and removed.
- **An MCP server** with OAuth. Each assistant is approved separately, as read-only or read-and-write, and can be revoked at any time.
- **Stated and inferred kept apart.** What the person says is stored as theirs. What a model derives is held as a proposal until the person confirms or declines it.
- **Provenance on every write.** Each item and each change records where it came from and which connected assistant, if any, wrote it.
- **Additive, reversible writes.** An assistant cannot permanently delete anything. Removal is a soft delete the person can undo; corrections keep the previous version.
- **Hosted in the EU.**

## What it is not

- Not an implementation of HCP. It predates the draft and does not conform to it; the comparison says exactly where.
- Not a general agent-memory library for developers. It is a product for the person whose memory it is.
- Not a study. The evidence comes from real, continuous use since mid-2026, by a small number of people, and mostly from one long-running workspace. It is a long case, not a sample.

## Contact

Open an issue here, or write through https://vault-radar.it.

# Vault Radar compared with HCP 2.0 draft 3

Compared against the working revision of the [Human Context Protocol](https://github.com/loyalagents/hcp-spec) at commit `324c4ee` (30 November 2026). Section numbers are the draft's.

Vault Radar (Vault for short) was built independently of this specification. The comparison is of behaviour: what a person and a connected assistant can and cannot do.

Sections read in full: Introduction, Path to v2 Final, 3.5 to 3.8, 3.11, 3.12, 4.4, 4.5, 4.7, 5.1, 6.1.3 to 6.1.5.1, 7.1 to 7.3, 8.1, 8.3, 8.6, 10, 12, 15, 18, G1. Not yet compared: the HTTP Binding (9), VC Evidence (14), the Health and Education profiles (16), Delegated Authorization (17), Security and Privacy Considerations (21).

## Where behaviour already matches

| HCP draft 3 | Vault |
|---|---|
| Every entry records what kind of party asserted it: the person, a model, or an issuer (4.4) | Stated and derived items are kept apart, and each write records its source. There is no issuer-attested kind. |
| An inference stays an inference until the person confirms it (3.8) | Stricter in one respect: a derived change is held as a proposal and is not part of the memory until confirmed. |
| Confirmation is the person's own act; a model's judgment that they would agree does not count (3.11 invariant 6, 18.5) | Proposals are decided by the person in the app, or by an assistant acting on the person's explicit answer in the conversation. |
| Conflicts are detected on write and surfaced; the provider may propose a resolution, only the person carries it out (4.7, 4.7.4, 15) | A new fact is compared with existing ones on write; a conflict produces a proposal to retire the older fact, which only confirmation applies. |
| A revision creates a new version; the earlier one is kept (5.2.4) | Cards are versioned; retired facts keep their successor and the reason. |
| A Context Client cannot hard-delete over MCP (5.4.2) | No tool deletes permanently. Removal is a soft delete with a restore. |
| Natural language is a conformant way to view, correct and remove entries, with confirmation before writes (18.5) | This is the normal way Vault is used from an assistant. |
| Access over MCP, with the server as an OAuth resource server (10, 13.5) | Yes. |
| The person can list and revoke grants (18.4) | Yes: connected assistants are listed, and each can be changed or revoked. Consent history is kept. |
| Provenance set by the provider, not taken from the request (3.5) | The source is set by the server from the authenticated client. |

## Where it differs

| HCP draft 3 | Vault | Comment |
|---|---|---|
| Grants are scoped to categories and to purposes the person approved (4.5, 6.1.5.2) | Consent is per assistant: read only, or read and write. No categories, no stated purpose. | The largest gap. |
| Temporary access is the default, 4 hours, at most 24; persistence needs a separate act (6.1.3, 6.1.4) | Consent lasts until revoked. | A work assistant used every day would be re-approved every day under the default. Whether the separate act for persistence is enough in practice is something a work-context pilot could report. |
| At most 20 entries per query, relevance-ordered, never paginated; no bulk retrieval by a client (5.1, 7.2, 7.3) | Search is relevance-ordered and bounded, but list tools are paginated and an assistant can read through a whole kind of item. | Deliberate: "what is on my agenda", "which commitments are open with this client" and "show me everything pending" are enumerations, not relevance queries. See the open point below. |
| Entries are returned as disclosures with a use-until time (7.4, 7.6) | Results are returned as text for the assistant, with identifiers for follow-up calls. No use-until. | |
| An audit log the person can read and filter, and a per-client disclosure summary (8.3, 8.6) | Every tool call is logged without content. The operator sees aggregates; the person does not yet have a view. | The data needed for a disclosure summary is partly there (client, tool, time, outcome); categories and purposes are not, since grants do not carry them. |
| Governance operations are not carried over MCP (10.1) | Deciding a proposal, which is the confirmation act, is available to an assistant with write consent. | Related to hcp-spec issue 47. In practice the person confirms in conversation far more often than in the app. |
| A discovery document, the HTTP Binding for clients run by other organisations, export and import in HCP form (19, 9, 18.3, 5.4) | OAuth metadata only. MCP only. Export in Vault's own format, no import. | |
| Model-inferred entries are stored, labelled, and quarantined on conflict (4.4, 4.7.2) | Derived items are proposals outside the memory until confirmed. | Different mechanism, same guarantee to the reader: an assistant never receives an unconfirmed guess as a fact. |

## What the draft does not yet cover, from a work-memory point of view

1. **Entries that are mainly about someone else.** A work memory consists largely of notes about clients and colleagues. 3.2.1 allows an entry to "mention other people" and gives an incidental example. It does not say whether a profile of a named third party is conformant content, how its sensitivity is set when it states a health or family fact about that third party, or how a grant can be scoped by whom an entry is about. Reported as a specification issue.

2. **Enumeration as a legitimate request.** The quantity bound in 7.2 treats reading through a category as adversarial. For agenda, open commitments and pending decisions it is the task. A bound per kind of item, or a class of entries that may be listed in full under an explicit grant, would let a work assistant conform without losing its main use.

3. **Structured items.** A commitment has a counterparty, a due date and a state that changes; an appointment has a time and participants. The General Context Profile models statements. Carrying such items as statements loses what makes them useful; a profile for commitments and appointments may be worth considering.

4. **Decisions waiting for the person.** HCP defines proposals only for conflicts (4.7.4). Vault uses the same pattern more widely: a proposed change to a card, a proposed merge of two cards, a proposed commitment. The pilot measures in G1.2 (how often proposals are accepted, how long they stay open) apply to all of them.

## What Vault could report as pilot evidence (G1.2)

From data already recorded, as counts only:

- how often conflicts between facts arise, how they are resolved, how often the proposed resolution is accepted, how long they stay open
- the same for proposed changes to cards and commitments
- how often the person corrects or retires what is stored, and from which source
- how often each connected assistant reads and writes, and the error rate
- the size of the access log relative to the rest

Not available: whether a response was better with the memory than without it. There is no replayable test of that yet.

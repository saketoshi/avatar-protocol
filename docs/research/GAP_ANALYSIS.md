# What is missing (P0)

Survey date: 2026-12-26. The grounds are in [STANDARDS_MAP.md](STANDARDS_MAP.md).

## Conclusion

Of 14 needs, 5 are met by existing standards as they are. 6 are met by an "agreement on how to use" existing standards. Only 3 are truly missing: 2 of them are small data fields, and the remaining 1 (a way to show it is the same individual after moving) is not built now.

## Verdicts

Verdict: **Enough** = use as is. **Agreement** = only a convention that fills the room the standard leaves. **Missing** = no corresponding field was found.

| # | Need | Verdict | What we use | Remaining work |
|---|---|---|---|---|
| 1 | Communication, long processing, progress | Enough | A2A Task, MCP Tasks | None |
| 2 | Version negotiation | Enough | `A2A-Version`, `A2A-Extensions`, MCP's per-request version | None |
| 3 | Publishing and discovering capabilities | Enough | Agent Card, `server/discover`, AI Catalog if needed | None |
| 4 | Authenticating the peer | Enough | TLS, OAuth, Agent Card signatures | None |
| 5 | Delegation from the owner | Agreement | OAuth (`sub` is the owner, `client_id` the agent) | A2A itself has no field for acting on behalf of someone, so decide to carry it in the token |
| 6 | Withdrawing permission | Agreement | Short expiry, token revocation, SSF if needed | Decide the maximum time from withdrawal to stop |
| 7 | Service terms (cost, time, required data, cancellation) | **Missing** | Placed in MCP `_meta` and an A2A extension | Decide a small set of common fields |
| 8 | Invitation, declining, discussing terms, leaving | Agreement | A2A Task states and an extension | Decide how to read the states and the invitation's data fields |
| 9 | Telling "wants to" from "is allowed to" | Agreement | Existing authorization and A2A states | Record the two in separate fields |
| 10 | Record of an experience's result | **Missing** | Existing signatures such as JWS | Decide the minimum fields of the content |
| 11 | Preventing double execution, and resending | Agreement | A2A `messageId`; for MCP, tool input | Duplicate detection by `messageId` is optional in A2A, so make it mandatory. MCP has no common mechanism, so each tool carries an `operationId` |
| 12 | Showing it is the same individual across operators | **Missing (large)** | No established method | Not built now. Consider after confirming demand |
| 13 | Handing over a personality | Agreement | Ordinary file distribution, A2A Artifact | Genome decides the format |
| 14 | Payment | Enough (out of scope) | AP2, UCP and others | Not used in the initial scope |

## Details of the 3 missing items

### 7. Service terms

Neither MCP tools nor A2A capability descriptions have fields for cost, duration, use of data or cancellation terms. UCP has prices and return terms, and cancellation terms are in the draft of its next version, but it assumes shopping orders and is too heavy for a case such as "play a puzzle on a mock budget".

As a result, an LLM would have to read and judge terms written freely in descriptions. That is weak both against misreading and against instructions planted in descriptions. A small number of machine-readable fields is needed.

Terms are, however, **the other party's own statement**; enforcing the limit is the execution runtime's job.

### 10. Record of an experience's result

Existing drafts for records aim at auditing "which operation was permitted and what happened". None has fields for "which activity it joined and how it ended under the rules of the world". For Genome to change through experience, it needs a record of facts, not a narrative.

The envelope (signature) uses what exists, and only the content is defined. Impressions and emotions are not included. Those belong to the private memory of the receiving side.

### 12. Identity after moving

Existing identifiers are tied to an operator's administrative scope or domain. Genome can also be copied (fork), so "is it the same individual?" is a question of definition as well as technology.

There are three reasons not to build it now. There is no use for it yet. The definition of copying and continuity awaits Genome's research. AIMS and AAuth are in motion, and building first is likely to duplicate them. For the time being, "identifiers are valid only within an operator" and moving is treated as a new individual.

## What would change these verdicts

- If the fields for 9 or 10 turn out not to be used in World and Runtime experiments, remove them.
- If A2A 1.1 or an official extension defines acting on behalf of someone or revocation, drop our agreement and switch to it.
- The 14 needs were drawn from the plan, not from actual use. The verdicts are provisional until they are tried on two independent runtimes.

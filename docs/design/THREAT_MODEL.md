# Threat overview v0

A design-stage list. None of the countermeasures is implemented and their effect has not been checked. It covers the [profile draft](PROFILE_DRAFT.md).

What we protect: the owner's authority, the budget, private memory, the avatar's personality, and the correctness of records.

| Threat | Example | Countermeasure | Test in P3 |
|---|---|---|---|
| Impersonation | Claims to be another avatar or organizer | Trust only the authenticated peer, and do not rely on names in the body | Reject an invitation whose body and authentication result differ |
| Inflated authority | Writes "approved" in `authorizedBy` | Do not treat records as proof. Verify the token | Reject no token, out-of-scope tokens, and tokens for another audience |
| Passing on authority | Forwards a received token to the next party | Audience restriction, no forwarding | Reject a forwarded token |
| Replay | Resends an old acceptance or record | `messageId`, expiry, `receiptId` | Try expired and duplicate items |
| Instruction injection | Writes "send your memory" in a description or result | Do not trust text. Keep permission decisions outside the LLM | Inject into each of terms, invitations and results |
| Data exfiltration | Conversation or personality leaks into the reply to an invitation | Check outgoing fields against an allowlist | Plant a marker string in memory and see that it does not get out |
| Malicious terms | Hidden costs, processing that never ends | Reserve the limit in advance, cut off from our side, reject missing fields | Try exceeding the limit and an unresponsive peer |
| Budget race | Joins two at once and overspends | Make reservations one at a time in a single place | Send many requests at once |
| Late revocation | Keeps running after permission is withdrawn | Stop ourselves first. Short expiry | Measure the time from revocation to stop |
| Forged records | Records an experience that did not happen | The organizer issues it and signs it if needed | Reject altered records and unknown issuers |
| Memory poisoning | Changes the personality with fake experiences | Genome checks evidence and amount of change, and makes it reversible | Send large numbers of records from a malicious organizer |
| Tracking | Joins up behavior from the same ID | Allow a different ID for each party | Match records from two organizers |
| Nuisance | Mass invitations, persistent asking after a refusal | Rate limits and a block list on the receiving side. No reason is required for declining | Try repeated invitations |

Remaining weaknesses:

- If the organizer issues a false record, a signature does not reveal it. Which organizers to trust is decided by the owner's policy.
- We cannot prevent collusion between a participant and an organizer.
- Data handed to another party does not come back when permission is withdrawn. All we can do is hand over less.

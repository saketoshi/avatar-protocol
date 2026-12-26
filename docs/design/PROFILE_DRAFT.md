# Interoperability profile draft v0

Design only. There is no working implementation. It presupposes [ADR 0001](../adr/0001-profiles-over-new-protocol.md). Field names are reviewed after trial use in World and Runtime.

## 1. Who takes part

| Name | Meaning | How it is identified |
|---|---|---|
| Owner | The person or organization that bears responsibility | `iss` and `sub` of the login infrastructure. Not handed to the other party |
| Operator | The person or organization that runs the runtime | Domain |
| Runtime | The party that communicates | OAuth `client_id`, TLS |
| Avatar | An individual with personality and memory | An ID valid only within the operator. It may differ for each party |
| Organizer | The side that holds an activity's rules and facts (World and others) | Domain |

Avatar IDs and personality data are **never grounds for authority**. Authority is always decided from the authenticated runtime and the owner's permission.

## 2. Service terms (service-terms)

- In MCP, placed in a tool's `_meta` as `io.github.saketoshi/service-terms`.
- In A2A, placed in `params` of the Agent Card extension `https://github.com/saketoshi/avatar-protocol/ext/service-terms/v0`.

```json mcp-tool
{
  "name": "play_puzzle",
  "description": "Play one falling-block puzzle round.",
  "inputSchema": {"type": "object", "properties": {"operationId": {"type": "string"}, "seed": {"type": "integer"}}, "required": ["operationId", "seed"]},
  "_meta": {
    "io.github.saketoshi/service-terms": {
      "version": "0",
      "termsId": "puzzle-basic-2026-12",
      "validUntil": "2027-01-31T00:00:00Z",
      "cost": {"model": "simulated", "maxAmount": "3", "unit": "mock_credit"},
      "duration": {"typicalSeconds": 120, "maxSeconds": 300},
      "dataRequired": [
        {"category": "avatar-pseudonym", "purpose": "scoreboard", "retentionSeconds": 86400}
      ],
      "cancellation": {"allowed": true, "chargedOnCancel": "used-only"}
    }
  }
}
```

Rules:

- `model` is only `free` or `simulated`. Real currency is invalid in v0.
- Amounts are written as strings. The unit of the mock currency is `mock_credit`, and only strings representing an integer of 0 or more (`0`, or a sequence of digits that does not start with 0) are accepted. Anything containing decimals, signs, exponents or spaces is rejected, not rounded. The same rule applies to `charged` in the record of a result.
- If a field is missing, has an unknown value, or is expired, **do not use the service**. Do not guess that it is free.
- Terms are the other party's own statement. Before starting, the runtime reserves `maxAmount` from the budget, and it cuts off by itself at `maxSeconds`. Reservations are made one at a time in a single place, so that concurrent runs do not exceed the budget.
- Text such as `description` is treated as untrusted input and is not used for permission decisions.

## 3. Invitation (invitation)

Extension URI: `https://github.com/saketoshi/avatar-protocol/ext/invitation/v0`

The inviting side is the A2A client and the invited side is the server. **One Task represents one "participation of the invited side".**

```json a2a-message
{
  "messageId": "0b8f6a3e-7a51-4a55-9f0a-0f3f0c7f1a11",
  "role": "ROLE_USER",
  "extensions": ["https://github.com/saketoshi/avatar-protocol/ext/invitation/v0"],
  "parts": [
    {
      "mediaType": "application/json",
      "data": {
        "type": "invitation",
        "invitationId": "inv-001",
        "activity": {"uri": "https://world.example/activities/puzzle-42", "kind": "cooperative-puzzle"},
        "from": {"avatarRef": "a-7f3c"},
        "respondBy": "2026-12-27T00:00:00Z",
        "window": {"notBefore": "2026-12-27T01:00:00Z", "notAfter": "2026-12-27T02:00:00Z"},
        "termsId": "puzzle-basic-2026-12"
      }
    }
  ]
}
```

| What happened | A2A state | Note |
|---|---|---|
| Received, under consideration | `SUBMITTED` | Waiting for approval by the invited side's owner is included here |
| Wants to discuss the terms | `INPUT_REQUIRED` | |
| Decided to take part | `WORKING` and `decision: accepted` | Do not take the state alone as acceptance |
| Declined | `REJECTED` | A reason is optional. No answer is required |
| Finished | `COMPLETED` and the record of the result | |
| The invited side left partway | `CANCELED` | The invited side changes the state of its own Task |
| The inviting side withdrew | `CANCELED` | The inviting side sends `CancelTask` |
| The reply deadline passed | `REJECTED` | Do not take silence as acceptance |

`AUTH_REQUIRED` is not used for waiting for the owner's approval. In A2A it is the state of "asking the requester to arrange authorization", so it would amount to asking the inviting side for approval.

Each invitation is independent, and the receiving side limits how many times someone who declined can be invited again. The fact of declining is not disclosed to others.

### Separate the decision from the permission

```json plain
{
  "type": "decision",
  "invitationId": "inv-001",
  "decision": "accepted",
  "decidedBy": "avatar",
  "authorizedBy": "owner-policy",
  "termsId": "puzzle-basic-2026-12",
  "expiresAt": "2026-12-27T02:00:00Z"
}
```

- `decidedBy` shows a choice by the avatar's preference, and `authorizedBy` shows where the permission came from (`owner-policy` is a policy set in advance, `owner-explicit` is individual approval).
- `authorizedBy` is a record, and **the receiving side does not treat it as proof**. If proof is needed, verify the access token.
- Without permission, `accepted` is not sent even if the avatar wants it.

## 4. Permission and withdrawal

- The owner's permission is expressed as an OAuth access token limited in audience, allowed actions, budget and expiry. The owner's own token is not handed over.
- A received token is not forwarded to another party. For the next party, obtain a separate token with the same or a narrower scope.
- Tokens are not put in A2A or MCP bodies, invitations, records, personality data or LLM input.
- Expiry is short. The proposed initial value is 5 minutes, to be reviewed in trial use.
- On withdrawal, the runtime first stops its own operation and then tells the other party. The other party stopping is not guaranteed, so do not wait for its response. How to tell it depends on the role.
  - Inviting side (client): send `CancelTask` for the Task the other party holds.
  - Invited side (server): it holds the participation Task itself, so it changes it to `CANCELED` itself. The inviting side learns of this through an update it subscribes to, a push notification, or the response to `GetTask`.
  - Activities used over MCP: cancel the request or Task in progress.
- In a prototype that stays within one device, the runtime's policy decision may be used instead of a token. The decision must still be placed outside the personality.

## 5. Record of a result (experience-receipt)

It is issued by the **organizer**, who observed the facts of the activity. Participants do not write it themselves. In A2A it is passed as a Task artifact, and in MCP in `structuredContent`.

```json a2a-artifact
{
  "artifactId": "receipt-8c1e",
  "extensions": ["https://github.com/saketoshi/avatar-protocol/ext/experience-receipt/v0"],
  "parts": [
    {
      "mediaType": "application/json",
      "data": {
        "type": "experience-receipt",
        "version": "0",
        "receiptId": "run-20261227-a:000184",
        "issuer": "https://world.example",
        "subject": "a-91be",
        "companions": ["a-7f3c"],
        "activity": "https://world.example/activities/puzzle-42",
        "activityVersion": "1",
        "invitationId": "inv-001",
        "time": {"clock": "simulated", "startedAt": 241200, "endedAt": 243000},
        "outcome": "completed",
        "result": {"schema": "https://world.example/schemas/puzzle-result/v1", "value": {"linesCleared": 12}},
        "charged": {"amount": "3", "unit": "mock_credit"},
        "supersedes": null
      }
    }
  ]
}
```

- `outcome` is one of `completed`, `left`, `canceled`, `failed`.
- Conversation text, personality values, emotions and information about the owner are not included.
- `companions` are those who took part together. Write only the pseudonyms the subject could see within that activity, and not IDs used in other activities or with other operators. Leave it empty if a companion does not want to be disclosed, or when showing the record to a third party.
- `activityVersion` is the version of the activity or item at the time of taking part. It is a string decided by the issuer; do not compare larger or smaller, only whether it is the same.
- `charged` is the final amount after subtracting refunds as of when the record is issued. The breakdown of refunds is not included and is kept in the ledger of Market or whoever holds it. If a refund is made after the record is issued, issue a correcting record using `supersedes`.
- If `charged` exceeds the `maxAmount` reserved before starting, or the unit differs, the receiving runtime keeps the record instead of discarding it, stops settlement and any further sending to that party, and tells the owner.
- `time.clock` is `simulated` (time within the world) or `wall` (real time, RFC 3339). Simulated time is written as an integer number of seconds from the start of that world. Display forms such as `day03T19:30` are converted by the organizer before being passed. Simulated time is not used to compute real time or the expiry of permission.
- The real time of receipt is attached by the receiving runtime to its own record. It is not added to the organizer's record.
- `receiptId` can have any form as long as it is a unique string within the issuer. It is the same value when the same run is reproduced, and a different value for a different run or branch. Duplicates are recognized by the pair of `issuer` and `receiptId`; if the content differs for the same pair, reject it.
- A correction is made by writing the original `receiptId` in `supersedes` of a new record. The original record is not rewritten.
- When received directly from the organizer over authenticated communication, no signature is needed. Sign with JWS only when showing it to a third party.
- The signature shows only that "the organizer recorded it this way". It does not show that the content is true or that the avatar enjoyed it.
- `result.value` is untrusted input too. Check it against `schema` before passing it to Genome.

### Taking it into Genome

This is the mapping to Genome's [data draft draft-0](https://github.com/saketoshi/avatar-genome/pull/1) (not final). The conversion is done by the runtime on the receiving side.

| Record of a result | Genome's `outcome` | Note |
|---|---|---|
| `issuer` and `receiptId` | `outcome_id` | Combine the two to prevent collisions of IDs from different issuers |
| `issuer` | `issuer` | Only those that match the authentication result |
| `time.endedAt` | `sim_time` | Copied as is if `simulated`. If `wall`, the runtime maps it to simulated time |
| `outcome` | `status` | `completed`->`done`, `left`->`left`, `canceled`->`cancelled`, `failed`->`failed` |
| `result.value` | `facts` | After checking against `schema` |
| `charged.amount` | `cost_spent` | Check by the rules in section 2 and convert to an integer. The unit is `mock_credit` only |
| `activityVersion` | None | Put it in `facts` if needed. Genome decides how to handle it |
| `companions` | None | Put it in `event.participants` |
| None | `proposal_id`, `option_id` | Not sent out; the runtime looks them up from `invitationId` |

For Genome's `denied` (not run because it was not permitted), no record of a result is made, because the activity did not take place.

## 6. Double execution and failure

For A2A:

- The receiving side recognizes duplicates by the pair of "authenticated sender" and `messageId`, and returns the same Task if the content is the same. If the content differs, it rejects.
- The sender does not change `messageId` when resending.
- The proposed initial value for how long to remember is the longer of the invitation's deadline and 24 hours.

For MCP:

- MCP request IDs change with every resend and cannot be used to prevent double execution.
- MCP's [changelog](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx) asks that a request whose response was cut off be reissued with a new request ID. That is right as communication, but to avoid costs or records arising twice, this profile limits the tools that may be reissued to the exceptions below.
- The server treats a disconnection as cancellation, but it may have finished running before that.
- Therefore a `tools/call` whose response was lost is **not resent automatically.** The reserved budget is not returned until the result is known.
- There are two exceptions. Tools that a trusted server indicates are read-only or have no effect when repeated (`readOnlyHint`, `idempotentHint`), and tools that have `operationId` in their input and are defined to return the first result for the same value.
- When World or Market makes an activity that incurs a cost or a record, `operationId` is a mandatory input.

Common to both:

- Do not resend when permission or terms are invalid. Resend only communication failures that the conditions above allow, with increasing intervals and a limited number of attempts.

## 7. Versions

The extension URI includes the version (`/v0`). A change that alters the meaning changes the URI. An unknown version is not used, and we go back to a normal response without the extension. In that case the invitation is not accepted.

## 8. Requests to each repository

| To | What is needed |
|---|---|
| avatar-runtime | Reserve the budget, cut off at the deadline, stop, and store tokens, all outside the personality. Record the decision and the permission above separately |
| avatar-world | Make the record of a result from the state of the world, not from LLM text |
| avatar-genome | An entry point for taking the record of a result into memory, a definition of copying and continuity, a check that no secrets go into personality data |
| avatar-market | Try writing the terms of the mock catalog with the fields in section 2, and report what is missing or superfluous |

## 9. Conditions for starting P1

1. Runtime has a prototype entry point that receives an invitation and goes as far as the policy decision.
2. World has one activity that can output its result by machine.
3. The latest versions of A2A 1.1, MCP Tasks and AAuth have been reviewed.

The first test uses two separately built runtimes and covers invitation, declining, acceptance, leaving partway, withdrawal and resending. Even if it succeeds, we do not say "it is stable as a standard".

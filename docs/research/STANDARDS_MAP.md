# Comparison of existing standards (P0)

Survey date: 2026-12-26. Each specification was checked by reading the original text of the version in the table below. Exceptions are listed at the end under "What we could not confirm".

## Conclusion

- **A2A** is enough for exchanges between avatars, and **MCP** for avatars using services and activities. We create no new communication standard.
- **WebMCP** centers on situations where a person and an AI share a browser screen. It states explicitly that fully autonomous use without a browser screen is out of scope.
- **AP2** is a payment standard and is not used in the initial scope. Its idea of "checking the scope of permission by machine and returning a receipt for the result" is still a useful reference.
- For identity and delegation we use existing standards of the OAuth family. The compilations for AI agents (AIMS, AAuth) are both drafts, so we track them without depending on them.

## 1. The 4 central standards

| | MCP | A2A | WebMCP | AP2 |
|---|---|---|---|---|
| Role | An AI uses tools and data | Agents ask each other for work | A web page shows tools to the AI in the browser | Permission and evidence for payments by agents |
| Version checked | [2026-07-28](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx) | [v1.0.1](https://github.com/a2aproject/A2A/blob/main/CHANGELOG.md) (2026-05-26). v1.1.0-rc exists | [Community Group draft](https://github.com/webmachinelearning/webmcp) (`33c77fa`, 2026-12-23) | [v0.2.0](https://github.com/google-agentic-commerce/AP2/blob/main/CHANGELOG.md) (2026-04-28) |
| Maturity | Final. Features of the core specification have, as a rule, at least 12 months' notice before removal (can be shortened to 90 days for serious vulnerabilities). Extensions are not covered | Final. But 0 extensions have been promoted to official so far | Draft. Not a W3C standard | Before 1.0. Standardization has moved to the [FIDO Alliance](https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/) |
| Implementations | Many official SDKs (Python checked at 2.4.1) | Official SDKs for Python, Go, JS, Java, .NET, Rust (Python checked at 1.4.1) | Offered as a trial in Chrome 149 and Edge 150. Opera and the ChatGPT desktop app support it ([implementation status](https://github.com/webmachinelearning/webmcp/blob/main/implementation-status.md)) | Reference implementation exists |
| License | Moving from MIT to Apache-2.0. New contributions to the specification are also Apache-2.0. Documents other than the specification are CC-BY-4.0 | Apache-2.0 | W3C Software and Document License | Apache-2.0 |
| In this project | **Adopt** (avatar -> service) | **Adopt** (avatar <-> avatar) | On hold (only when building screens for people) | Out of scope (ideas for reference only) |

### MCP: points that matter for this design

- The 2026-07-28 version removed connection state management and moved to sending the version and capabilities with every request. Designing from knowledge of older versions (2025-11-25 and earlier) leads to mismatches.
- Long processing left the core and became the [Tasks extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2663-tasks-extension.md) (Beta). Cancellation is "cooperative"; the server has no obligation to stop.
- There is now an [Events extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md) (Beta) that launches on external events. It can be used to notify of new articles or invitations.
- Our own information can be placed in `_meta`. The specification says that tool annotations must not be trusted unless they come from a trusted server.
- Tool definitions have no fields for cost, duration or cancellation terms (confirmed by searching the schema).

### A2A: points that matter for this design

- A Task has states for submitted, working, waiting for input, waiting for authorization, completed, failed, canceled and **rejected**. Invitations and declining can be expressed with these.
- For authorization obtained while waiting for authorization (`AUTH_REQUIRED`), it states explicitly that the scope, representation, validity period and meaning of revocation are "**not defined**" ([specification](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) 7.6.4).
- The core has no field showing on whose behalf an agent is acting (a [third-party analysis](https://insights.bostonidentity.com/research/a2a-protocol-2026-05-28-a2a-protocol) makes the same point).
- `messageId` is mandatory, but using it to detect duplicates is optional (3.3.1).
- An Agent Card can be signed.
- Extensions are identified by URI and anyone can define one ([about extensions](https://github.com/a2aproject/A2A/blob/main/docs/topics/extensions.md)).
- Related experimental extensions: [CRATB-Auth](https://github.com/a2aproject/experimental-ext-cratb-auth) (proof of identity tied to a responsible party), [Structured Input](https://github.com/a2aproject/experimental-ext-structured-input) (typed additional input), [OID4VP In-Task Authorization](https://github.com/a2aproject/experimental-ext-oid4vp-auth) (passing proofs while waiting for authorization; the closest to the gap above).

### WebMCP: why we do not adopt it

"Out of scope" in the [explainer](https://github.com/webmachinelearning/webmcp/blob/main/README.md) lists fully autonomous processing without a browser screen and replacing server-side integration. On the other hand, using tools prepared for people headlessly is among its goals. MCP suits our use, which connects server to server, so we do not adopt WebMCP. We reconsider it when World or Market reaches the stage of building screens that people watch together.

### AP2: ideas to borrow

- The user signs what they confirmed, and the conditions for use are attached in a form a machine can check. **Unknown conditions are treated as a failure.**
- The verifying side returns a signed receipt for both success and failure.
- The screen that grants permission runs on fixed, non-AI processing.
- Permission to pay does not mean permission for personality or for behavior in general.

## 2. Identity and delegation

| Standard | Status (as of the survey date) | Where it helps |
|---|---|---|
| OAuth 2.0 family (RFC 8693, 8707, 9396, 9449, 9700) | Published as RFCs | Delegation, audience restriction, fine-grained permission, protection against theft. **This is our foundation** |
| [AIMS](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/) (draft-ietf-wimse-aims-01) | IETF WG draft, informational. Dated 2026-11-02 | How to combine existing standards. A guide for runtimes: confirmation on a screen alone is not authorization, do not let the LLM touch credentials, at least 7 audit items, and more |
| [AAuth Protocol 1.0 draft 00](https://openid.net/specs/aauth-protocol-1_0.html) | OpenID Foundation WG draft. Dated 2026-12-06 | A server the person chose handles permissions across organizations together. The direction is close, but it has just been transferred and is likely to change |
| [ID-JAG](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/) | IETF WG draft | Central management by an organization's login infrastructure. Used by MCP's [enterprise authorization extension](https://github.com/modelcontextprotocol/ext-auth) |
| [Delegate SD-JWT](https://datatracker.ietf.org/doc/draft-ietf-oauth-delegate-sd-jwt/) | IETF WG draft -00 | Proof of a chain of permissions. It admits that it is hard for an individual to announce revocation widely, and recommends short expiry |
| SSF / CAEP / RISC 1.0, AuthZEN 1.0 | OpenID final specifications | Notifying revocation, querying policy decisions |

The [Agent Identity Standards Map 2026](https://startwithidentity.com/reports/agent-identity-standards-map-2026/) (as of 2026-10-30) was the starting point for this list.

**An important gap:** an AIMS identifier is defined as unique within one administrative scope. An AAuth identifier is tied to the provider's domain. Neither defines how an avatar stays "the same individual" when it moves to another operator.

## 3. Portability of personality and memory

| Format | Version and status | Assessment |
|---|---|---|
| [Agent File (.af)](https://github.com/letta-ai/agent-file) | Apache-2.0. Being updated | For Letta. Bundles settings and memory. Emptying secrets on export is a useful reference. Part of long-term memory (Passages) is not supported |
| [Character Card V3](https://github.com/kwaroran/character-card-spec-v3) | MIT family. Last updated 2024-07 | For exchanging chat characters. Embeds JSON in an image. Does not cover history of change or evidence |
| [Soul Spec](https://github.com/clawsouls/soulspec) | v0.5, code is Apache-2.0 | Distributes personality mainly as text files. Led mainly by one company |
| [Soul Protocol](https://github.com/sshekhar563/soul-protocol) | v0.4.0, MIT | Includes the 5 personality factors, values, memory, change and signed history; its content is the closest to Genome. Adoption could not be confirmed |
| [AI Catalog](https://github.com/Agent-Card/ai-catalog) | v0.9 (candidate for 1.0) | Not a personality format but a mechanism that publishes a list of A2A and MCP components and shows their origin by signature |

None is a de facto standard. Deciding the format of the content is avatar-genome's responsibility; this repository deals only with how it is carried. Genome would do well to include Soul Protocol among its comparisons.

## 4. What commerce standards already have

- [UCP](https://github.com/Universal-Commerce-Protocol/ucp) (version 2026-08-25): prices, return and warranty terms (type and description), the buyer's consent to data use and contact. Subscription renewal and cancellation terms are not in this version; they are in the draft of the next version (main).
- [ACP (Agentic Commerce Protocol)](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) (version 2026-04-17): checkout procedure, conveying the reason for cancellation.
- [x402](https://github.com/x402-foundation/x402): payment over HTTP. Has extensions for signed offers and receipts.

These are standards for "buying things for people" and do not deal with "the avatar itself using an experience". When Market moves to actual buying and selling, it should first consider mapping to UCP rather than fields of its own.

## 5. Records of results and records of consent

- Signed records of actions are crowded with individual drafts. Examples: [ACTA receipts](https://datatracker.ietf.org/doc/draft-farley-acta-signed-receipts/) (-04), [Agent Audit Record](https://datatracker.ietf.org/doc/draft-gilda-audit-agent-audit-record/) (-04). They are not endorsed by the IETF. It is too early to settle on one.
- The [proposal](https://arxiv.org/html/2606.04193v1) (a paper before peer review) that "the record should be written by the receiving side, not by the one who acted" matches World's policy that "facts are decided by the world, not by the LLM's narrative".
- For consent to the use of people's personal data there is a [guide to expressing ISO/IEC TS 27560 in DPV](https://w3c-cg.github.io/dpv/guides/consent-27560.html). It is a Community Group report, not a W3C standard. It is not needed while only synthetic data is used.

## What we could not confirm

- We have not tried actual interoperation with the SDKs. We checked only the documents, the schemas and the format of the examples in the documents.
- We did not read AAuth 1.0 from start to finish. We searched the full text by term and found no procedure for showing that it is the same individual after changing provider.
- For ACTA, ID-JAG, SSF and AuthZEN we checked only the overview and status, without reading the body.
- We did not reread the RFC texts this time.
- For OASF (AGNTCY, v1.2.0) we checked only that it exists and how it is being updated.
- The plan's roadmap mentions "ACP" without saying whether it means the Agentic Commerce Protocol or the Agent Communication Protocol.

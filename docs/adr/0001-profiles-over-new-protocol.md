# ADR 0001: Define how to use existing standards instead of creating a new one

- Status: proposed (waiting for the owner's review)
- Date: 2026-12-26

## Context

The plan asks us to publish a profile (an agreement on usage) rather than a new standard if existing specifications are enough. In the [gap analysis](../research/GAP_ANALYSIS.md), 3 of the 14 needs required new fields.

## Decision

1. Use A2A 1.0 between avatars, and MCP 2026-07-28 from avatar to service.
2. Define only three small kinds of data ourselves: service terms, invitations and records of results. Carry them in A2A extensions and in MCP's `_meta`, so that normal communication still works with parties that do not support them.
3. Use the OAuth family for identity and delegation, and create no token or signature scheme of our own.
4. Do not use WebMCP until the stage of building screens for people, nor AP2 until the stage of considering actual payments.
5. Do not deal with identity across operators.

## Other options considered

| Option | Why not adopted |
|---|---|
| Our own "avatar standard" | 11 of 14 needs overlap with what exists. Not worth the maintenance burden |
| Make everything MCP | MCP assumes a relationship of using tools; it has no states for an equal party declining or discussing terms |
| Make everything A2A | It would force providers of games and articles to pretend to be agents. MCP components could not be used either |
| Adopt AAuth right away | The direction fits, but the first version of the WG draft has only just come out |
| Adopt Soul Protocol or similar as a whole | The personality format is Genome's responsibility. Adoption cannot be confirmed either |

## Consequences

- We need to follow updates to the standards. A2A 1.1, MCP Tasks and Events, and AAuth are reviewed again before P1 starts.
- The extension identifiers are for the draft and may change.
- Implementation does not start until prototype interfaces for World and Runtime are both ready.

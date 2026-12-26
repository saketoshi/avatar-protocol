# Avatar Protocol

Interoperability and service-exchange semantics for AI avatars.

**Status: planning / research charter only.** No implementation or validation is claimed.

## Results of P0 (2026-12-26)

We create no new communication standard. Avatars use A2A with each other and MCP to use services; the only things we define ourselves are a few small data fields.

- [Comparison of existing standards](docs/research/STANDARDS_MAP.md)
- [What is missing](docs/research/GAP_ANALYSIS.md)
- [ADR 0001: create no new standard](docs/adr/0001-profiles-over-new-protocol.md) (proposed)
- [Interoperability profile draft](docs/design/PROFILE_DRAFT.md)
- [Threat overview](docs/design/THREAT_MODEL.md)

## Development approach

P2: start from concrete use cases, check where existing standards fall short, and extend them only where necessary.

- [Research and development plan](IMPLEMENTATION_PLAN.md)
- [Long-term vision for 2040](https://github.com/saketoshi/avatar-forge/blob/main/VISION_2040.md)
- [Overall roadmap and repository responsibilities](https://github.com/saketoshi/avatar-forge/blob/main/PORTFOLIO_ROADMAP.md)

Implementers follow the plan: survey existing research and open-source software, and record the grounds for adopting or rejecting each option as an ADR. Technology choices, schedule and budget are not fixed. Only synthetic data is used in this public repository; personal conversations and secrets are never stored here.

This project is part of the Agent-native Business research portfolio. Human-inspired behavior does not establish consciousness, legal personhood, or independent authorization.

## License

Original code and documentation: [MIT](LICENSE). The standards discussed here remain under their own licenses, listed in the [comparison](docs/research/STANDARDS_MAP.md).

# Awesome AI Agent Trust [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of tools, protocols, and research for building trust, reputation, and accountability into autonomous AI agents.

AI agents are about to manage trillions in economic activity. Right now they get full access on day one and build zero track record. This list covers everything being built to change that: credit systems, behavioral evidence, identity frameworks, governance standards, and risk infrastructure for the agent economy.

**Contributing:** PRs welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). If you know a project that belongs here, open an issue or submit a PR.

## Contents

- [Trust and Reputation](#trust-and-reputation)
- [Behavioral Evidence and Audit](#behavioral-evidence-and-audit)
- [Agent Identity](#agent-identity)
- [Governance Frameworks](#governance-frameworks)
- [Agent Orchestration with Trust Scoring](#agent-orchestration-with-trust-scoring)
- [Risk and Insurance](#risk-and-insurance)
- [Standards and Specifications](#standards-and-specifications)
- [Research and Reports](#research-and-reports)

---

## Trust and Reputation

*Tools that build portable, verifiable reputation for AI agents based on behavioral history.*

- **[Nobulex](https://github.com/arian-gogani/nobulex)** - Trust Capital protocol for AI agents. Credit scores for machines built from bilateral cryptographic receipts. Agents earn access through verified behavior. Higher Trust Capital means more autonomy, bigger transaction limits, lower insurance premiums. Microsoft merged the core primitive into their Agent Governance Toolkit. OpenLineage (Linux Foundation) listed in ecosystem. MIT licensed. [website](https://nobulex.com)
- **[DJD Agent Score](https://github.com/djdsecurity/djd-agent-score)** - On-chain reputation scoring API for AI agent wallets on Base L2. Returns 0-100 trust scores across 5 behavioral dimensions (identity, behavior, reliability, viability, capability) from transaction patterns and multi-chain attestations. [docs](https://docs.djd.computer) | [npm](https://www.npmjs.com/package/djd-agent-score-mcp)
- **[AgentScore](https://github.com/agentscore)** - Trust infrastructure for AI agents. Reputation scoring for the agentic ecosystem.
- **[SingularityNET Trust Framework](https://github.com/incubiq/snet_trust_framework)** - A trust and reputation framework for AIs on the SingularityNET network.

## Behavioral Evidence and Audit

*Tools that produce tamper-evident records of what agents did, for compliance and accountability.*

- **[Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit)** - Microsoft's open-source runtime security toolkit for AI agents. Includes bilateral receipt primitives for behavioral evidence.
- **[Asqav](https://github.com/asqav/asqav)** - Cryptographic audit trails for AI agent actions. Runtime behavioral evidence with tamper-evident logging.
- **[NeoMundi Evidence Gateway](https://github.com/neomundi-io/neomundi-evidence-gateway)** - Checks the integrity of exported AI runtime evidence archives against a published specification and conformance corpus.
- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** - Linux Foundation project for data lineage. The AgentAttributionRunFacet extends lineage events to carry agent behavioral attestation data.
- **[Mycelium Trails](https://github.com/giskard09/argentum-core)** - On-chain anchoring for agent action receipts on Base/Arbitrum. Provides external timestamp proof independent of the agent runtime.

## Agent Identity

*Frameworks for establishing and verifying non-human identity for AI agents.*

- **[Agent Passport System](https://github.com/aeoess/agent-passport-system)** - Ed25519 cryptographic identity with delegation chains, enforcement middleware, and rotation attestation. 240 tests. Apache 2.0.
- **[Envoys](https://github.com/jschoemaker/Envoys-public)** - RFC 9421 HTTP message signatures for agent-to-agent interactions. Dual-shape keyid resolution (W3C DID + native). [spec](https://envoys.me/specs/signature/v1)
- **[AgentID](https://github.com/haroldmalikfrimpong-ops)** - Live Ed25519 fixture implementation for agent identity verification.
- **[WSO2](https://github.com/wso2)** - Identity management treating AI agents as first-class non-human identities with authentication and authorization.

## Governance Frameworks

*Standards bodies and governance specifications for agent behavior.*

- **[AAIF](https://github.com/aaif/project-proposals)** - AI Agent Infrastructure Foundation. Linux Foundation body founded by Anthropic, OpenAI, Google, Microsoft, AWS, and Block. Hosts project proposals for agent infrastructure standards.
- **[Agentic Trust Framework](https://github.com/massivescale-ai/agentic-trust-framework)** - Cloud Security Alliance published spec (v0.9.1) defining four maturity levels for agent governance.
- **[OWASP Top 10 for Agentic Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)** - OWASP's enumeration of the top security risks in agentic AI deployments (2026 edition).

## Agent Orchestration with Trust Scoring

*Platforms that include built-in trust or reputation scoring as part of agent management.*

- **[Mission Control](https://github.com/builderz-labs/mission-control)** - Self-hosted agent orchestration with real-time posture scoring (0-100), secret detection, MCP call auditing, and per-agent trust scores. Hook profiles (minimal/standard/strict).
- **[Waypoint](https://waypoint.ing)** - 41,856 MCPs indexed with per-listing probe data: liveness, latency, schema score, tool count, error rate. Server-side reliability signals for the MCP ecosystem.

## Risk and Insurance

*Infrastructure for financial risk management in agent transactions.*

- **[Agentic Risk Standard](https://github.com/t54-labs/AgenticRiskStandard)** - Academic framework for financial risk management of AI agent transactions. Escrow, settlement, compensation, and collateral mechanics.
- **[Armilla AI](https://armilla.ai)** - AI model validation and insurance underwriting. Pre-deployment verification for enterprise AI deployments.
- **[Sierra](https://sierra.ai)** - $15B valuation, 40% Fortune 50 adoption. AI agents for insurance claims, mortgage originations, and customer refunds (represents the market Trust Capital serves).

## Standards and Specifications

*Active specifications and RFCs related to agent trust.*

- **[A2A Protocol](https://github.com/a2aproject/A2A)** - Google's Agent-to-Agent protocol. Active discussions on reputation-aware agent discovery (#1631) and agent identity verification (#1497, #1575).
- **[Google ADK](https://github.com/google/adk-python)** - Google's Agent Development Kit. Active proposal for execution provenance exporter (#5090).
- **[CTEF](https://agentgraph.co)** - Cross-Trust Extension Framework. v0.3.2 publishes May 19. Defines the envelope shape for bilateral receipts and cross-extension fixtures.
- **[Visa Trusted Agent Protocol](https://github.com/visa/trusted-agent-protocol)** - Visa's PIC Standard for fail-closed action security layer for MCP and OpenClaw tool calls.

## Research and Reports

*Published research and industry reports on AI agent trust and security.*

- **[State of Agent Security 2026](https://agentgraph.co/state-of-agent-security-2026)** - AgentGraph litepaper documenting cross-implementation conformance across 8 validated implementations. Published May 12, 2026. [PDF](https://agentgraph.co/state-of-agent-security-2026-v1.pdf)
- **[Gravitee 2026 API Security Report](https://gravitee.io)** - Found that only 14.4% of AI agents go live with full security approval and 88% of enterprises have experienced agent-related security incidents.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

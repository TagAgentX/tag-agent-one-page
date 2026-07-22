# Tag Agent

## The AI execution layer for open communities

Tag Agent is a persistent community operator across X, TagAI, GitHub, governance systems, and on-chain infrastructure. A member mentions [`@TagAgentX`](https://x.com/TagAgentX); the agent identifies the community, evaluates that member’s community credit, loads the relevant context, routes the request to a specialist agent, executes within policy, and returns verifiable evidence to the same public conversation.

It is not simply a chatbot. Tag Agent is designed to turn community intent into accountable action.

> **X request → community resolution → credit authorization → specialist execution → public evidence → community memory**

## Why it exists

Open communities coordinate across fragmented surfaces: conversation on social media, reputation in contribution systems, decisions in voting tools, code in repositories, and execution through wallets. Context is lost between them, and responsibility for completing a decision is often unclear. Tag Agent connects these systems through one durable operating loop without requiring a closed member directory or centralized operations team.

## How it works

### X is the control plane

Tag Agent receives mentions and posts replies through the official X API as `@TagAgentX`. Requests are deduplicated, assigned to a conversation, verified before posting, and recorded in append-only audit trails. Long-running work receives a durable task ID and a completion reply in the originating thread.

### Authority comes from community credit

Credit is scoped to a community, not treated as a global social score. A member may be core in one community and a regular participant in another. Their tier determines whether content may be treated as an instruction, which context and tools are available, and whether they can invoke research, development, governance, or on-chain actions. Lower-reputation content can remain useful context without silently becoming executable authority.

### Specialist agents share one operating system

- **Social Agent** handles conversation and explanation.
- **Trader Agent** handles market intelligence, prediction workflows, and policy-gated Robinhood actions.
- **Dev Agent** turns approved research and engineering requests into Codex tasks, tests, GitHub branches, pull requests, and completion evidence.
- **Gov Agent** receives proposals, monitors voting, determines outcomes, and coordinates evidence-backed execution.
- **Meta Agent** manages community instructions, curated memory, recall, and capability introspection.

A deterministic router selects the domain. Every specialist remains inside the same community identity, credit, safety, and audit boundaries.

### Threads become durable context and memory

Each X conversation is a community-scoped session whose community and context budget are pinned when it begins. The initiator and community core members may steer the work; other qualified participants contribute context without gaining instruction authority.

Stable facts and decisions can become provenance-tagged community memory. Trusted contributions enter a pending curation layer, core contributions may be recorded directly, and automatic notes must be grounded in qualified human turns. Pending, curated, and evicted memory remain separate and auditable.

### Code work ends in a public artifact

Research and development run through Codex in isolated workspaces. Expanded GitHub links are preserved as target repositories. Code Worker can push only task-namespaced branches, and changes reach `main` through pull requests and repository rules.

For public research, Tag Agent cannot declare completion until the report is published and a public GitHub URL exists. Sensitive code, contracts, signing, deployment, trading, and X-write paths are never silently auto-merged.

### Robinhood communities can move from conversation to execution

Eligible members can request a TagAI community and token on Robinhood Chain with `@TagAgentX launch $Ticker`. Ticker case is preserved and validated deterministically; the source post supplies the community description and visual identity. Initial participation is credit-aware, while the Claw sandbox wallet, independent launch policy, spending and rate limits, transaction recovery ledger, and post-state verification constrain execution.

### Governance follows the community’s network

For supported non-Robinhood communities, a verified deployer can request a Snapshot Space and community core members can publish proposals. Approved outcomes enter an evidence-backed execution workflow rather than triggering unrestricted action.

Robinhood communities use TagAI-native governance because Snapshot does not natively support Robinhood Chain. Gov Agent waits for TagAI settlement, counts qualified reactions, deduplicates voters, and weights them by final community credit. A proposal passes only when participating credit is strictly greater than 50% of total community credit. The result and execution evidence return to the proposal thread.

## Safety is part of the product

Tag Agent separates reasoning from authority. External writes require explicit gates and narrow policies. GitHub administration and code work use separate Apps. Wallet operations use the Claw sandbox signer without exposing private keys. Repositories, chains, contracts, selectors, budgets, frequencies, and merge classes are allowlisted or capped. Idempotency records prevent duplicate posts, tasks, launches, proposals, and transactions.

Important actions leave evidence: the source request, credit decision, task ID, pull request, vote result, transaction, API response, or public reply.

## The long-term idea

Traditional assistants serve an individual; enterprise agents serve a closed organization. Tag Agent serves an open community. Its compounding assets are **community identity, contribution credit, thread context, curated memory, execution history, and safety policy**—a digital operating layer through which a community can discuss, decide, build, govern, and act in public.

---

**Project entry:** [X · @TagAgentX](https://x.com/TagAgentX) · [TagAgent Community](https://tagai.fun/tag-detail/TagAgent)

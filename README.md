# Andy Shah

**Financial systems | Agentic infrastructure | Quantitative research**

I build financial systems and the controls that let software act on money safely: agent authorization, consented financial data, cash-flow forecasting, and quantitative research infrastructure.

My background spans an MBA from NYU Stern, structured credit, financial-crime investigations, private-equity underwriting, and founder-led enterprise work. That operating context is useful because many expensive software failures in finance are semantic or authority failures before they are computational ones.

## My role

Across the systems below, I work as founder and technical product lead. I define product direction, architecture constraints, acceptance criteria, and release decisions, and I review implementation at the source, test, and system-evidence level. Development uses AI-assisted engineering tools under my direction; the decisions and boundaries documented in these case studies are ones I own and can defend technically.

## Selected technical work

### [BoxFetch](https://github.com/Andy11-cpu/boxfetch-case-study)
**Controlled execution infrastructure for AI agents**

A system for giving software agents useful capabilities without giving them unbounded authority. The architecture combines MCP, OAuth 2.0 and PKCE, scoped permissions, purchase entitlements, spending controls, digest-bound human approval, idempotent state transitions, audit evidence, and a constrained execution runtime.

**Focus:** agent authorization, secure execution, transaction controls, human-in-the-loop decisions, PostgreSQL, TypeScript, Next.js.

### [Monaith](https://github.com/Andy11-cpu/monaith-case-study)
**Financial graph intelligence and probabilistic forecasting research**

A financial intelligence platform that treats accounts, transfers, repayments, recurring behavior, and cash flow as a connected temporal system. The forecasting work separates deterministic known obligations from learned residual uncertainty and preserves explicit boundaries between observed facts, model outputs, and product claims.

**Focus:** financial graphs, transaction reasoning, probabilistic forecasting, Plaid, PostgreSQL, TypeScript, Python model workers.

### [SHARK](https://github.com/Andy11-cpu/shark-case-study)
**Causal, reproducible quantitative research infrastructure**

A short-horizon mathematical pattern-discovery laboratory built around point-in-time information boundaries, immutable acquisition evidence, canonical PostgreSQL memory, bounded historical views, and explicit rejection of hypotheses that do not survive independent testing.

**Focus:** OCaml, PostgreSQL, intraday market data, experimental design, numerical research, reproducibility.

### [PIASSES](https://github.com/Andy11-cpu/piasses-case-study)
**Institution-oriented financial data infrastructure**

A provider-neutral architecture for consented financial data with REST and MCP interfaces over one application core. The system emphasizes exact money representation, provenance, explicit missing-data semantics, durable consent state, idempotency, auditable authorization, and replaceable institution adapters.

**Focus:** financial data contracts, consent, provenance, MCP, REST, PostgreSQL, TypeScript.

## Working principles

- **Financial semantics before convenience.** A technically valid number is still wrong if its economic meaning is wrong.
- **Authority must be explicit.** Reading, spending, mutating, approving, and deleting are different powers and should be modeled that way.
- **Evidence classes should not collapse.** Synthetic, sandbox, offline, live, and production evidence support different claims.

## Portfolio boundary

The production and research repositories behind these projects remain private. The public repositories linked above are sanitized architecture case studies. They document system design, technical decisions, validation methods, corrections, and current limitations without publishing proprietary source code, credentials, customer data, internal runbooks, or security-sensitive implementation detail.

The intent is to make the reasoning and evidence inspectable even where the code is not.

# Andy Shah

**Financial systems | Agentic infrastructure | Quantitative research**

I work at the intersection of finance, software, and applied AI. My recent work has focused on systems where technical correctness has economic consequences: financial data, agent authorization, forecasting, research reproducibility, and the controls required when software is allowed to act rather than merely advise.

My background includes an MBA from NYU Stern, structured credit, financial crime investigations, private equity underwriting, and founder-led enterprise work. I use that operating context to frame technical problems in terms of incentives, risk, evidence, and measurable outcomes rather than features alone.

## Selected technical work

### [BoxFetch](https://github.com/Andy11-cpu/boxfetch-case-study)
**Controlled execution infrastructure for AI agents**

A system for giving software agents useful capabilities without giving them unbounded authority. The architecture combines MCP, OAuth 2.0 and PKCE, scoped permissions, purchase entitlements, human approval, idempotent state transitions, audit evidence, and a constrained execution runtime.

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

## How I approach systems

I tend to work from a few durable principles:

- **Economic meaning before interface convenience.** A technically valid number is still wrong if the financial semantics are wrong.
- **Authority should be explicit.** Systems that can spend, mutate, approve, or disclose need narrower permissions than systems that can read.
- **Evidence should survive the result.** Important outputs should be traceable to the data, policy, model, or approval that produced them.
- **Missing is not zero.** Unknown, unavailable, unsupported, stale, and genuinely zero observations should not collapse into one state.
- **Research must be allowed to fail.** A rejected hypothesis is useful if the experiment was causal, reproducible, and honestly specified.
- **Production claims require production evidence.** Development, synthetic, sandbox, and live evidence are different classes of proof.

## Portfolio boundary

The production and research repositories behind these projects remain private. The public repositories linked above are deliberately sanitized architecture case studies. They document system design, technical decisions, validation methods, and current limitations without publishing proprietary source code, credentials, customer data, internal runbooks, or security-sensitive implementation detail.

The objective is simple: make the work inspectable without pretending that disclosure is the same thing as rigor.

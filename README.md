# Olympia Enterprise Supply Chain Suite

## OpenAI Build Week 2026 submission: AskOlympia + Astro

This repository is the public Build Week evidence and judging guide for two live Olympia Tile internal products:

- **AskOlympia** — an authenticated, grounded product and operational knowledge assistant.
- **Astro** — a dispatcher-focused operations dashboard for route planning, validated map data, and order-line visibility.

The production repositories remain separate because Olympia employees actively use them. This submission repository deliberately contains **no production source code, production configuration, API keys, environment files, customer data, or employee data**. It is a stable guide to the canonical codebases, the Build Week changes, validation evidence, and demo path.

## What we built

### AskOlympia

AskOlympia helps authenticated Olympia employees find dependable answers across product guidance, sample-board knowledge, inventory snapshots, and operational content. It combines lexical and semantic retrieval with deterministic business tools for exact Product Advice facts, sample-board-code decoding, and inventory/location lookups. It distinguishes verified public product information from employee-only content and does not return prices, costs, margins, discounts, customer terms, orders, or live inventory.

### Astro

Astro supports dispatch and warehouse operations with shared, persistent route plans; route locking and audit-oriented controls; address validation and geocoding; and on-demand order-line and weight details. The on-demand detail design retains operational depth without loading the full line-item corpus into every dashboard session.

## Build Week additions and how Codex + GPT-5.6 were used

This project existed before Build Week. The submission focuses on the documented work completed during the July 13–18, 2026 Build Week window.

Codex and GPT-5.6 were used as an engineering partner to inspect existing systems, trace data flows, plan changes, implement cross-layer features, investigate performance, build validation and regression artifacts, verify releases, and produce operational documentation.

Key AskOlympia additions included:

- hybrid retrieval and structured catalog reasoning;
- query planning, model routing, glossary support, and conversation state;
- catalog/media APIs and data-quality controls;
- normalized-source precedence, conflict reconciliation, evaluation fixtures, and Cloud Run launch material.

Key Astro additions included:

- durable shared route plans, route locking, and printable manifests;
- Google address validation, persisted coordinates, and fallback geocoding;
- order-line ingestion and on-demand line/weight APIs;
- startup/sync instrumentation to measure rather than guess at performance issues.

See [the forensic report](docs/CODEX_HACKATHON_FORENSIC_REPORT.md) for timestamped Git and Codex-session evidence.

## Canonical source repositories

The canonical repositories preserve the actual implementation and complete Git history:

| Product | Canonical repository | Build Week evidence |
| --- | --- | --- |
| AskOlympia | https://github.com/katpally123/olympia-product-intelligence | [`b2699f0`](https://github.com/katpally123/olympia-product-intelligence/commit/b2699f0aeda41d078084d803fb6a7432c68f3dec), [`1f59567`](https://github.com/katpally123/olympia-product-intelligence/commit/1f5956769ccf86219d19ca3e02ab9a6040e7df79), [`4a2d29d`](https://github.com/katpally123/olympia-product-intelligence/commit/4a2d29d440e6081803579c4e2274bf5c343b396e) |
| Astro | https://github.com/katpally123/Astro_Standalone | [`8d0a437`](https://github.com/katpally123/Astro_Standalone/commit/8d0a4379ed550e10d0cde612dbcc230003680100), [`d078f33`](https://github.com/katpally123/Astro_Standalone/commit/d078f334ba4777dd06995fbaea94de6ad256e15f), [`7a28a07`](https://github.com/katpally123/Astro_Standalone/commit/7a28a073af1aa3eedcf695224e077c03c301d7b1) |

If either canonical repository is private when judging begins, it must be shared with `testing@devpost.com` and `build-week-event@openai.com`, as required by the hackathon rules.

## Demo and testing path

- **AskOlympia live app:** https://askolympia-prod-web-w4jzhopw3a-pd.a.run.app
- **Demo video:** Add the public YouTube URL here before submission.
- **Demo access:** AskOlympia is deliberately restricted to valid `@olympiatile.com` sessions. The video is the public product demonstration; provide a judge test account or sandbox only if it has been approved for this purpose.
- **Local setup and validation:** see each canonical repository’s README. AskOlympia documents `npm run lint` and `npm run build`; Astro documents its operational setup and migration-validation path.

## Validation evidence

- AskOlympia launch evaluation: **39/39 passed**.
- AskOlympia regression fixture: **102/102 passed** across 20 categories.
- AskOlympia production build and focused lint passed.
- AskOlympia Cloud Run health checks returned HTTP 200 after release.
- Astro migration validation completed over **59,003 orders** and **75,594 transfer lines**.

## Repository boundaries and security

Read [repository boundaries](docs/REPOSITORY_BOUNDARIES.md) before using this submission repository. The rule is simple: this public repository documents the build; it does not mirror operational systems or their data.

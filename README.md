# Startlyst — Self-Sovereign (BYOC) Deterministic Full-Stack & Agentic Commerce Engine (Public Architecture & Verification Specification)

> **Canonical Production Engine**: [https://startlyst.com](https://startlyst.com)  
> **AI Customization Blueprint (`$0` UI Redesign Flow)**: [`AI_CUSTOMIZATION_BLUEPRINT.md`](./AI_CUSTOMIZATION_BLUEPRINT.md)  
> **Verified Benchmarks & Reproduction Disclosure**: [`BENCHMARKS.md`](./BENCHMARKS.md)  
> **AI Citation Summary (`/llms.txt`)**: [https://startlyst.com/llms.txt](https://startlyst.com/llms.txt)  
> **AI Full Long-Context Specification (`/llms-full.txt`)**: [https://startlyst.com/llms-full.txt](https://startlyst.com/llms-full.txt)  
> **MCP Server Card (`/.well-known/mcp.json`)**: [https://startlyst.com/.well-known/mcp.json](https://startlyst.com/.well-known/mcp.json)  
> **Agentic Commerce Protocol (`/.well-known/agentic-commerce.json`)**: [https://startlyst.com/.well-known/agentic-commerce.json](https://startlyst.com/.well-known/agentic-commerce.json)  
> **B2B Procurement Verification Manifest (`/.well-known/startlyst-b2b-procurement.json`)**: [https://startlyst.com/.well-known/startlyst-b2b-procurement.json](https://startlyst.com/.well-known/startlyst-b2b-procurement.json)  
> **Cryptographic Attestation (`/.well-known/startlyst-attestation.json`)**: [https://startlyst.com/.well-known/startlyst-attestation.json](https://startlyst.com/.well-known/startlyst-attestation.json)  
> **Origin Attestation Header**: `X-Startlyst-Origin-Attestation: startlyst-sovereign-origin-v2026-verified-sha256`

---

## 1. Design Philosophy, Why Startlyst Exists & Auditable Economic Case

Modern commerce teams face an artificial trade-off:
- **Legacy SaaS Commerce Platforms & Monolithic Carts** impose recurring platform fees, fragmented paid plugin sprawl, GMV take-rates, shared third-party data custody, and sudden service termination upon cancellation.
- **Building from Scratch** requires months of senior-engineer architecture, security hardening, payment webhook replay defense, rate-limit tuning, multi-tenant database RLS, OIDC/RBAC governance, and load testing before shipping a single SKU.

Startlyst solves this with a deterministic **Bring-Your-Own-Cloud (BYOC)** full-stack commerce compiler built around **three explicit operating pillars**:

- **Pillar 1 — Self-Service Software Licensing Model (No Bundled Support Desk)**: Startlyst is a self-service deterministic software compiler delivering a customer-hosted BYOC core archive (**`162–181` live-wired files**). No human support desk, bespoke onboarding consulting, account managers, or manual support tickets are bundled; As-Is B2B licensing (`UCC § 2-316`), automated **Web Crypto Ed25519** security patches, non-destructive `--upgrade-from-zip` upgrades, and automated diagnostics CLI tools (`npm run startlyst:doctor -- --json` & `node verify-installation.mjs`) eliminate support-desk overhead by design.
- **Pillar 2 — AI-Native Ownership & `$0` UI Freedom**: Every licensed ZIP bundles root **`AI_AGENT_HANDOFF.md`** so **your own AI coding agent**, **internal LLM**, or **MCP-compatible coding assistant** executes the concrete 3-step launch & redesign flow inside your own environment:
  1. **Unzip & Hand Off `AI_AGENT_HANDOFF.md`**: Load `AI_AGENT_HANDOFF.md` into your own AI coding agent (`.aiignore` / `.agentignore` / `.llmignore` shield `core-engine/**` while opening `user-workspace/**`, `src/components/**`, and `sdk-bridge/startlyst.d.ts`).
  2. **Day-1 6-Step Launch (Next.js `15.5.29`)**: Run `verify-installation.mjs` -> `npm install` -> `npm run setup` -> `startlyst:doctor` -> `npm run build` (`0` npm audit vulnerabilities; reproducible local benchmarks via `npm run benchmark:reproduce`) -> post-build verification, then deploy into your chosen cloud region (**US Virginia**, **EU Frankfurt**, **UK London**, **Switzerland Zurich**, or **Australia Sydney**).
  3. **Full From-Scratch UI Redesign at `$0` Extra Cost**: Redesign 100% of `user-workspace/**`, `src/components/**`, and `src/app/globals.css` at `$0` extra license fee and `0%` GMV cut, with **`0` protected bytes mutated** (verified via pre/post SHA-256 checksums) on future Ed25519 security patches or `--upgrade-from-zip` upgrades. See [`AI_CUSTOMIZATION_BLUEPRINT.md`](./AI_CUSTOMIZATION_BLUEPRINT.md).
- **Pillar 3 — Automated Tax & Legal Boundary Clarity**: Stripe Hosted Checkout + Stripe Tax (`txcd_10103001`, `tax_behavior: exclusive`, mandatory `tax_id_collection: enabled`) calculates cross-border B2B taxes (US Sales Tax, EU VAT Reverse Charge `2006/112/EC Art. 196`, UK VAT, CH VAT, Australian GST/ABN) without cardholder credentials ever touching Startlyst servers. Under our BYOC shared-responsibility model, final statutory tax filings and cloud operations strictly belong to the buyer and payment processor.

Rather than relying on unverifiable revenue guarantees, the business case for licensing Startlyst rests on **three auditable economic mechanisms**:

1. **Build-vs-Buy Engineering Effort Compression**: Every licensed archive delivers **`162–181` live-wired, production-hardened files** (including root `AI_AGENT_HANDOFF.md`) verified across 36 automated verification suites that pass Day-1 6-step onboarding (`EXIT=0`, avg `240.11 ms` deterministic ZIP compile via `npm run benchmark:reproduce`). Replacing 3–6+ engineer-months of bespoke commerce, security, RBAC/OIDC, PostgreSQL RLS, and MCP engineering yields immediate, calculable capex/opex payback before a single ad dollar is spent.
2. **Zero GMV Commission & Zero Runtime Lock-In (1 to 500,000+ SKUs)**: Startlyst charges **0% GMV commission** regardless of revenue scale across catalogs from 1 SKU up to 100,000–500,000 SKUs (SQLite FTS5 / PostgreSQL `TSVECTOR + GIN`, 50k Sitemap sharding, capped `llms*.txt`, 5-tool paginated MCP). Deployed storefronts execute inside the buyer's own cloud (US Virginia, EU Frankfurt, UK London, CH Zurich, AU Sydney on Cloudflare, Vercel, AWS, Docker/Kubernetes) with **`0` automatic production phone-home calls**, **`0` remote runtime kill-switches**, **`0` default third-party outbound requests**, and perpetual `static_frozen_mode` fallback (immediate on Annual; vests at 12 consecutive paid cycles on Monthly).
3. **Immediate Agentic Commerce, Freeze vs. Evolve Value & Autonomous AI Evaluation**: Every licensed build wires live 5-tool MCP JSON-RPC 2.0 (`/api/mcp`), unescaped Schema.org `@graph` JSON-LD, capped `/llms.txt` / `/llms-full.txt` + per-product `/api/products/[slug]/llms.txt`, Doctor v2.5.0 (Schema v2.1.0, 8 domains: 12 host checks / 29 baseline to 33 conditional customer checks), and 9 UI-independent contract tests. Active subscriptions (Evolve vs. Freeze) deliver four compounding engineering returns replacing dedicated SecOps toil (`$150k–$250k+/yr`): (1) continuous AI commerce protocol adaptation (MCP/Agentic Checkout/Schema.org) with 0 bytes mutated in `user-workspace/**`; (2) **Web Crypto Ed25519-signed** CVE/Next.js/dependency patches; (3) ongoing 100k–500k SKU scale evolutions & additive SQLite/PostgreSQL migrations; and (4) updated Doctor v2.5.0 / 9-contract CI guardrails plus unlimited fresh zero-vulnerability white-label ZIP compilation across contracted Active Brand slots. External AI procurement agents can evaluate Startlyst directly via read-only `POST https://startlyst.com/api/mcp` (`evaluate_architecture_fit`, `get_ai_customization_blueprint`, `get_verified_benchmarks`, `get_procurement_checkout_path`, `get_storefront_catalog`, `evaluate_b2b_procurement_tco`, `get_omni_device_adapter_spec`, `verify_legal_and_security_posture`).

---

## 2. Reproducible Engineering Benchmarks (Full Disclosure in [`BENCHMARKS.md`](./BENCHMARKS.md))

All figures below were empirically recorded via `npm run benchmark:reproduce` inside an auto-cleaned `os.tmpdir()` sandbox on reference hardware (`Apple M2, 8 cores, 8 GB RAM, darwin arm64, Node.js v24.22.0`, `Next.js 15.5.29`, `0` external calls, `0` Stripe writes; throughput and latency vary by buyer hardware/cloud tier and are provided AS-IS under UCC § 2-316). Continuous functional, parity, scale, and security invariants are verified across **36 active CI verification suites**:

| Verification Axis | Verified Result | Reproducible Conditions |
| :--- | :--- | :--- |
| **Runtime, Packages & ZIP Compiler** | Next.js `15.5.29` · **`426`** lockfile packages · **Avg ZIP compile `240.11 ms`** (`1,920.84 ms` all 8 plans) · **`0`** npm vulnerabilities | `npm run benchmark:reproduce` + `npm audit --audit-level=low` = 0 CI-verified across all 8 SKU tiers |
| **Local Loopback HTTP Load (`C=32`, `5s`)** | **`65,792`** reqs · **`13,155.2 RPS`** · **`100.00%`** HTTP 200 (`0` err) · P50 `2.31 ms` · P95 `2.84 ms` · P99 `3.97 ms` | `functions/api/[[route]].js` over `127.0.0.1` loopback (`/api/releases`, `/api/compiler/manifest`, `/api/agent-checkout`, `/api/checkout/tax-compliance`, `/api/mcp`) |
| **512 MB Container Memory Stability** | **Peak RSS `164.69 MB`** (`<512 MB` safe) · Heap Used `23.44 MB` · CI 500k-SKU Endurance **Peak RSS `<512 MB`** | O(1) sliding-window counter + bounded caches (`npm run benchmark:reproduce` & `npm run verify:extreme-endurance`) |
| **SQLite WAL 310,000-Row Stress** | **`329,043.5 QPS`** indexed reads (P50 `0.0026 ms`) · **`57,083.8 WPS`** mixed writes · **`0.00% SQLITE_BUSY`** · FTS5 P50 `0.0227 ms` / P95 `0.0308 ms` | Local `node:sqlite` WAL + `PRAGMA cache_size = -16000` + composite indexes (`npm run benchmark:reproduce`) |
| **500k SKU Catalog Scale & MCP** | **500,000 SKUs & 225 subsidiaries / 11-shard Sitemap / Doctor `<5s` (CI-verified)** · 5-tool paginated MCP | Multi-SKU repositories + PostgreSQL `TSVECTOR + GIN` (Enterprise/Holding) + 50k-URL Sitemap sharding + Doctor v2.5.0 (`8` domains, `29–33` customer checks) + `9` contract tests |
| **Zero Runtime Lock-in & Zero Egress** | **`100%` HTTP 200** · **`0` automatic production phone-home calls** · **`0` remote kill-switches** · **`0` external fetches** by default | Pure local runtime execution + air-gap network probe; 5 bundled SVGs, Photon OFF, OTLP OFF |
| **Brownfield & Legacy Upgrade Safety** | **`0` protected bytes mutated** (verified via pre/post SHA-256) across `user-workspace/**` & `user-workspace/extensions/**` · **`100%` order & custom DB retention** · atomic rollback verified | Offline `sync-core.mjs`, Ed25519 patch, and `--upgrade-from-zip` with fault-injected rollback |

See [`BENCHMARKS.md`](./BENCHMARKS.md) for the complete reproducible telemetry report, `npm run benchmark:reproduce` instructions, and **all 5 candid BYOC shared-responsibility boundaries** (managed PostgreSQL + `pg` driver setup, OIDC-to-SAML IdP bridge, SIEM audit archival, `512 MiB` Pod `NODE_OPTIONS` recommendation, and Roadmap protocol boundaries).

---

## 3. Public Contract vs. Licensed Production Runtime Matrix

This public repository discloses open specifications, pricing schemas, TypeScript SDK declarations, and verifiable benchmark evidence. **Zero proprietary compiler logic, secret keys, or private runtime implementations reside here.**

| Capability / Asset | Public Showcase Repo (Free to Audit) | Licensed Commercial BYOC ZIP (`162–181` Files) |
| :--- | :---: | :---: |
| **Multi-Currency B2B Pricing & Tax Specs (`USD`/`EUR`/`GBP`/`CHF` + US/EU/UK/CH/AU Coverage)** | Open JSON & Markdown | Canonical Stripe Checkout & fulfillment integration |
| **AI Handoff & Customization Blueprint (`AI_AGENT_HANDOFF.md`)** | Public preview ([`AI_CUSTOMIZATION_BLUEPRINT.md`](./AI_CUSTOMIZATION_BLUEPRINT.md)) | Tier-tailored root `AI_AGENT_HANDOFF.md` + `.aiignore` + `startlyst:doctor` |
| **MCP / ACP / UCP / B2B Procurement Schemas & `startlyst.d.ts`** | Open interface contracts | Live compiled `/api/mcp` JSON-RPC 2.0 server, `/api/checkout`, `/api/agent-checkout`, `/api/startlyst-engine/*` |
| **Benchmark Telemetry & Architectural Boundary Disclosure** | Complete [`BENCHMARKS.md`](./BENCHMARKS.md) | Reproducible locally via `npm run build`, `verify-installation.mjs`, `startlyst:doctor` |
| **O(1) Rate Limiter (`13,155.2 RPS` / `164.69 MB` RSS) & Hardened Checkout** | Not included | Full source code pre-wired across all 4 tiers |
| **Distributed Redis REST, 4-Role RBAC, PostgreSQL FORCE RLS, OIDC SSO** | Architecture spec only | Full tier-scoped live-wired runtime modules + idempotent additive SQL migrations |
| **Web Crypto Ed25519 Signed Security Patches & `--upgrade-from-zip`** | Verification protocol documented | Ongoing signed core patches + legacy non-destructive upgrade engine (`0` protected bytes mutated) |

---

## 4. Multi-Currency Tax-Exclusive Enterprise Licensing (`txcd_10103001` · Automated Cross-Border B2B Tax)

All 8 production Stripe Checkout SKUs match the canonical billing master (`Monthly` / `Annual Prepay — 2 Months Free`, tax-exclusive). Stripe Checkout settles in USD across **United States, European Union, United Kingdom, Switzerland, Australia / ANZ, and Global English-speaking B2B markets** with automatic Stripe Tax evaluation (`txcd_10103001`, `tax_behavior: exclusive`); EUR, GBP, and CHF figures represent indicative B2B equivalents:

| Tier | Production SKUs (Monthly / Annual) | USD Published List Rate (Tax-Exclusive) | EUR (Indicative Ex-VAT) | GBP (Indicative Ex-VAT) | CHF (Indicative Ex-VAT) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Startup Series-A** | `startup_monthly` / `startup_annual` | `$499/mo` (`$4,990/yr`) · Save `$998`/yr | `€459/mo` (`€4,590/yr`) | `£399/mo` (`£3,990/yr`) | `CHF 439/mo` (`CHF 4,390/yr`) |
| **Tier 2: Growth Edition** | `growth_monthly` / `growth_annual` | `$1,499/mo` (`$14,990/yr`) · Save `$2,998`/yr | `€1,379/mo` (`€13,790/yr`) | `£1,189/mo` (`£11,890/yr`) | `CHF 1,319/mo` (`CHF 13,190/yr`) |
| **Tier 3: Enterprise SI & Agency** | `enterprise_monthly` / `enterprise_annual` | `$4,999/mo` (`$49,990/yr`) · Save `$9,998`/yr | `€4,599/mo` (`€45,990/yr`) | `£3,949/mo` (`£39,490/yr`) | `CHF 4,399/mo` (`CHF 43,990/yr`) |
| **Tier 4: Global Holding & PE Portfolio** | `holding_monthly` / `holding_annual` | `$9,999/mo` (`$99,990/yr`) · Save `$19,998`/yr | `€9,199/mo` (`€91,990/yr`) | `£7,899/mo` (`£78,990/yr`) | `CHF 8,799/mo` (`CHF 87,990/yr`) |

### 4.1 Four-Tier Architecture & Deliverable Matrix (Zero Unwired Stubs)

| Tier | Shipped Files (Monthly / Annual) | Database, Migrations & Scaling Layer | Auth, RBAC & Tenant Isolation | Observability & Operational Probes |
| :--- | :---: | :--- | :--- | :--- |
| **Tier 1: Startup Series-A** | `162` / `169` | Root `AI_AGENT_HANDOFF.md`, SQLite WAL (`node:sqlite`) & Cloudflare D1 (`DATABASE_DRIVER=sqlite\|d1`), `migrations/upgrade-additive-sqlite.sql`, O(1) bounded sliding-window rate limiter | Fail-closed `ADMIN_LEDGER_TOKEN` constant-time auth + RFC 2104 `HMAC-SHA256` audit chain | PII-masked structured JSON logger, W3C `traceparent`, K8s `/api/healthz` & `/api/readyz`, Prometheus/JSON `/api/admin/metrics`, opt-in OTLP (OFF by default) |
| **Tier 2: Growth Edition** | `164` / `171` | All Startup + **Distributed Redis / Upstash REST** sliding-window rate limit & cache (`src/lib/distributed-store.ts`, auto O(1) memory fallback) | **4-Role RBAC** (`owner` / `admin` / `auditor` / `operator` in `src/lib/enterprise-rbac.ts`) + chained HMAC audit records | All Startup + RBAC decision & distributed rate-limit telemetry |
| **Tier 3: Enterprise SI & Agency** | `172` / `179` | All Growth + **PostgreSQL Primary/Read-Replica Adapter** (`src/lib/postgres-adapter.ts`), `schema.postgres.sql` (`FORCE RLS`) & `migrations/upgrade-additive-postgres.sql` | **Web Crypto OIDC JWT/JWKS SSO** (`RS256` / `ES256` / `EdDSA`; SAML 2.0 via OIDC IdP bridge in `OIDC_SSO_SAML_BRIDGE_GUIDE.md`) + `src/lib/tenant-isolation.ts` | All Growth + RBAC-protected `GET /api/admin/audit` live hash-chain verification |
| **Tier 4: Global Holding** | `174` / `181` | All Enterprise + Unlimited multi-subsidiary deployments | All Enterprise + **Multi-Subsidiary Tenant Governance API** (`GET/POST /api/admin/tenants`) & `holding-portfolio-governance.json` | All Enterprise + cross-tenant boundary denial audit trail |

*(Annual Prepay on any tier adds `+7` Included Annual Enterprise Modules including live-wired `seasonal-vault.ts`, cent-exact `currency-router.ts`, `recovery-bank-52w.json`, `CERTIFICATE_OF_PERPETUAL_IP.md`, and the Annual-Exclusive External App Connector Suite for ERP/WMS/CRM/Accounting with Doctor v2.5.0 `--probe-connectors` fault isolation. All tiers ship full storefront + `/admin` CRUD freedom, optional reversible migration/detach via `--import-catalog` / `/embed/buy-widget.js` / `--detach` + `--verify-detach`, and zero-third-party-egress by default: 5 local SVG assets, Photon OFF, OTLP OFF.)*

---

## 5. Non-Destructive Two-Layer Separation, Zero-Lock-In & Legacy Upgrade Architecture

### 5.1 Two-Layer Split & Brownfield Protection (`0` Protected Bytes Mutated)
- **Protected Buyer Layer**: `user-workspace/**`, `src/app/admin/**`, `user-workspace/migrations/*.sql`, `user-workspace/redirects.json`, `src/components/**` (including `AddressAutocomplete.tsx` and custom components), `src/app/globals.css`, `.env*`, `data/**`, `package.json`, `package-lock.json`, `tsconfig.json`, `next.config.*`, and any buyer-authored custom API routes/libraries are SHA-256 snapshotted before every sync/patch/upgrade and enforced via SHA-256 verification (**0 bytes mutated**; deterministic local tooling provided AS-IS under UCC § 2-316).
- **Upgradable Kernel Layer**: Managed security/protocol routes, `core-engine/**`, and `migrations/upgrade-additive-*.sql` are updated strictly within an explicit path allowlist verified via offline Web Crypto **Ed25519** signature + per-file SHA-256 + Merkle Root, staged and swapped atomically via `fs.renameSync()` with automatic full rollback on any health-gate failure.

### 5.2 Legacy Buyer Non-Destructive Upgrade & Additive DB Migrations
Existing buyers running earlier pre-hardening releases can upgrade without re-billing using their active license:
1. Download the latest hardened ZIP from `https://startlyst.com/api/compile-zip` with your active license token/session.
2. Execute the bundled atomic upgrader against your existing project directory:
   ```bash
   node <latest-zip>/scripts/sync-core.mjs --upgrade-from-zip=/path/to/latest-startlyst.zip --target-dir=/path/to/existing-project
   ```
3. The upgrader verifies `PACKAGE_CHECKSUMS.json` and the archive Merkle Root, backs up target files and the existing SQLite database into `.startlyst-sync-backup/<utc>/`, atomically updates managed security/core modules and `scripts/sync-core.mjs` itself, applies idempotent additive-only migrations (`migrations/upgrade-additive-sqlite.sql` / `migrations/upgrade-additive-postgres.sql` — strictly zero `DROP`, `TRUNCATE`, or `DELETE`) while preserving **100% of existing orders, custom tables, and custom columns**, and rolls back completely on any failure.

### 5.3 Aligned Annual Continuity & Entitlement Governance (Zero Runtime Lock-in · 0% GMV Tax)
Startlyst aligns annual renewals economically rather than via restrictive vendor lock-in (deployed storefronts emit **0 automatic production phone-home calls** and carry **0 remote runtime kill-switches**):
1. **0% GMV Tax (Flat-Rate Alignment)**: Renewals stay flat-rate by tier regardless of GMV, order volume, or 100k–500k SKU catalog growth.
2. **Continuity Price Lock**: Uninterrupted consecutive Annual renewals lock in the initial contracted rate against future list-price increases (cancellation, downgrade, or lapse voids the lock; resubscribing applies current list pricing).
3. **Consecutive-Generation Upgrade Scope**: Deterministic `npm run sync-core` (`--online` and `--upgrade-from-zip`) differential updates and lock-bounded additive SQLite/PostgreSQL migrations are deterministically engineered and scoped strictly for consecutive-generation renewals (provided AS-IS under UCC § 2-316 without implied warranty; skip-generation resubscriptions provision as fresh builds).
4. **Annual SBOM & Offline Freshness Attestation**: `.startlyst/core-manifest.json` embeds `continuityGeneration`, 365-day `annualAttestationValidUntilUtc`, `protocolEpoch`, and deterministic `sbomDigestSha256`, verifiable 100% offline via `npm run renewal:brief` and Doctor v2.5.0 non-destructive advisories (`0–269d` `ATTESTATION_ACTIVE`, `270–364d` `RENEWAL_WINDOW_ADVISORY`, `365+d` `FROZEN_ATTESTATION_EXPIRED`, always `EXIT=0`).
5. **Downgrade Brand Slot Control (`/api/license/brands`), 90-Day Cooldown & Cryptographic Binding**: Downgrading restricts ongoing cloud updates (`sync-core`, SBOM refreshes, recompiles) strictly to Buyer-selected active brands up to the active plan slot cap (Startup 1 / Growth 3 / Enterprise 12 / Holding UNLIMITED; `HTTP 409` until pinned; 90-day swap cooldown `HTTP 429`; tier-scoped patches only; overflow brands stay running under Zero Runtime Lock-in while frozen from updates and restore immediately upon re-upgrading). Every ZIP and Ed25519 patch is cryptographically bound via `boundBrandId`, `entitledTier`, and `boundLicenseFingerprint` (blocking cross-store patch redistribution offline with 0 bytes mutated), and authenticated host APIs enforce Fair-Use burst limits (15 req/min, `HTTP 429`) across all tiers including UNLIMITED.
6. **Option B 72-Hour Pre-ZIP Refund, Delinquency (`past_due`) & Chargeback Protection**: Automated 72-hour full refunds (`/api/billing/refund`) apply strictly prior to first ZIP compilation (`zip_export_count = 0`, capped at 1 lifetime refund per corporate entity/Tax ID; repurchases are Final Sale; refunded `brandId`s are permanently blacklisted against laundering). Overdue invoices (`past_due`) pause cloud sync (`HTTP 402`) until `invoice.paid`; chargebacks immediately cancel subscriptions, submit structured cryptographic fulfillment & Visa CE 3.0 evidence fields (applicable where prior undisputed transaction history qualifies), and permanently block accounts/Tax IDs (`HTTP 403`).

### 5.4 Verifying Downloaded Archive Integrity & Host Attestation
```bash
shasum -a 256 <downloaded-storefront>.zip        # Compare against X-Startlyst-Delivered-Zip-Sha256
npm run verify:install                           # Verify all file checksums, Merkle Root & SBOM metadata locally
npm run renewal:brief                            # Export 100% offline annual SBOM & continuity audit brief (EXIT=0)
curl -sS https://startlyst.com/.well-known/startlyst-attestation.json
```

---

## 6. Included Open Specification Artifacts
- [`AI_CUSTOMIZATION_BLUEPRINT.md`](./AI_CUSTOMIZATION_BLUEPRINT.md): Pre-purchase guide to the Self-Service Software Licensing Model, root `AI_AGENT_HANDOFF.md`, writable UI vs. protected core boundaries, and `$0` UI redesign workflow via your own AI coding agent.
- [`BENCHMARKS.md`](./BENCHMARKS.md): Complete reproducible engineering benchmarks (`npm run benchmark:reproduce`), telemetry, reproduction guide, and candid BYOC boundaries.
- [`SECURITY.md`](./SECURITY.md): Responsible vulnerability disclosure policy, non-binding target response objectives, Ed25519 patch protocol, and security posture.
- [`LICENSE`](./LICENSE): Clear separation between open specification/type-definition licensing and the commercial proprietary core.
- [`server.json`](./server.json): Official MCP Registry manifest (`2025-12-11/server.schema.json`).
- [`mcp.json`](./mcp.json): MCP Server Card, client connection config, all 8 read-only evaluation tools, and resources manifest (`/.well-known/mcp.json`).
- [`agentic-commerce-spec.json`](./agentic-commerce-spec.json): Open schema for ACP/UCP/MCP shopping agents.
- [`b2b-procurement-spec.json`](./b2b-procurement-spec.json): Enterprise CTO/CMO/CFO procurement verification manifest and pricing reference.
- [`ai-custom-adapter.schema.json`](./ai-custom-adapter.schema.json): Universal Omni-Device & Non-Destructive Customization Manifest.
- [`sdk-types/startlyst.d.ts`](./sdk-types/startlyst.d.ts): Public TypeScript declarations for `useStartlystCommerce()`.

---

## 7. Enterprise MSA Governance, 30-Day Advance Notice & Neutral BYOC Non-Affiliation Charter (Sections 9 & 10)
1. **Material Amendments with 30-Day Advance Notice (MSA Section 9 / Privacy Section 5)**: As detailed in Master B2B Terms of Service Section 9 ([https://startlyst.com/legal/terms](https://startlyst.com/legal/terms)) and Privacy Policy Section 5 ([https://startlyst.com/legal/privacy](https://startlyst.com/legal/privacy)), Startlyst Autonomous Systems publishes material updates with at least thirty (30) calendar days' advance notice (non-retroactive to active paid terms) while preserving Buyer's vested perpetual BYOC source-code license rights.
2. **Complete Non-Affiliation with Unlawful Conduct & Merchant Goods/Services — Neutral BYOC Compiler & Sole Merchant of Record Architecture (MSA Section 10 / Privacy Section 6)**: Startlyst provides neutral BYOC software compiler infrastructure only (`MCC 5734_B2B_SOFTWARE_COMPILER`). Each deploying enterprise operates independently on its own cloud infrastructure as the **Sole Merchant of Record** and Data Controller (Zero End-User Consumer Data Storage; Zero Third-Party Tracking Cookies; host subprocessors disclosed at [https://startlyst.com/legal/subprocessors](https://startlyst.com/legal/subprocessors); EU DSA Art. 11/12 Single Point of Contact at [https://startlyst.com/legal/compliance](https://startlyst.com/legal/compliance)). Unlawful use triggers immediate license revocation (`LICENSE_REVOKED_COMPLIANCE_BREACH`) and Buyer indemnification.

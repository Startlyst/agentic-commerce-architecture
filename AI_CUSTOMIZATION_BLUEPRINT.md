# Startlyst — Self-Service Software Licensing Model & Customer AI Customization Blueprint

> **Purpose**: Public pre-purchase architecture reference explaining how Startlyst operates with **zero human support overhead** and how **your own AI coding agent**, **internal LLM**, or **MCP-compatible coding assistant** launches, fully redesigns the storefront UI at `$0` extra license cost, and self-repairs issues locally using root `AI_AGENT_HANDOFF.md` inside every licensed ZIP (`162–181` files).

---

## 1. Three-Pillar Operating Model

1. **Self-Service Software Licensing Model (No Bundled Support Desk)**: Startlyst is a self-service deterministic software compiler shipping a customer-hosted BYOC core archive. No human support desk, individual consulting calls, account managers, or manual ticket queues are provided. As-Is B2B commercial licensing (`UCC § 2-316`), offline-verifiable **Web Crypto Ed25519** security patches, non-destructive `--upgrade-from-zip` upgrades, and automated diagnostics CLI tools (`npm run startlyst:doctor -- --json` & `node verify-installation.mjs`) eliminate support-desk overhead by design.
2. **AI-Native Ownership & Zero-Cost UI Freedom (`$0` Extra License Fee)**: Once extracted, all setup, regional cloud adaptation, from-scratch visual redesign, custom component additions, and environment troubleshooting execute inside your own repository under your own AI coding agent or engineering team.
3. **Automated Tax & Legal Boundary Clarity**: Stripe Hosted Checkout + Stripe Tax (`txcd_10103001`, `tax_behavior: exclusive`, mandatory `tax_id_collection: enabled`) calculates local B2B taxes (US Sales Tax, EU VAT Reverse Charge, UK VAT, CH VAT, Australian GST/ABN) automatically without cardholder data touching Startlyst servers. Under our BYOC shared-responsibility model, final statutory tax filings and cloud infrastructure operations strictly belong to the buyer and payment processor.

---

## 2. Concrete 3-Step Pre-Purchase AI Launch & Redesign Flow

| Step | Action | Outcome |
| :--- | :--- | :--- |
| **Step 1** | Unzip the verified archive (`162–181` files) and point **your own AI coding agent**, **internal LLM**, or **MCP-compatible coding assistant** to root `AI_AGENT_HANDOFF.md`. | Root `.aiignore` / `.agentignore` / `.llmignore` shield `core-engine/**` while opening `user-workspace/**`, `src/components/**`, and `sdk-bridge/startlyst.d.ts`. |
| **Step 2** | Run the verified Day-1 6-step launch sequence (`verify-installation.mjs` -> `npm install` -> `npm run setup` -> `startlyst:doctor` -> `npm run build` -> `verify-installation.mjs`). | Builds Next.js `15.5.29` (`0` npm vulnerabilities; `EXIT=0`, reproducible benchmarks via `npm run benchmark:reproduce`) and deploys into your own regional cloud (US Virginia, EU Frankfurt, UK London, CH Zurich, or AU Sydney) with `0` default third-party outbound fetches. |
| **Step 3** | Instruct your own AI coding agent to redesign 100% of `user-workspace/ui/Storefront.tsx`, `user-workspace/brand.config.ts`, `user-workspace/custom-styles.css`, `src/components/**`, and `src/app/globals.css`. | **`$0` additional license fee**, **`0%` GMV commission**, and **`0` protected bytes mutated** (verified via pre/post SHA-256 checksums) whenever future Ed25519 patches or `--upgrade-from-zip` upgrades execute. |

---

## 3. Two-Layer Ownership Boundary

- **Writable Buyer-Owned Layer (`0` Bytes Mutated on Core Upgrades)**: `user-workspace/**`, `user-workspace/extensions/**` (typed business-logic hooks including `MiddlewareExtension` & `onInboundConnectorWebhook` in `user-workspace/extensions/index.ts`), `user-workspace/migrations/*.sql` (SHA-256 tamper-guarded buyer SQL migrations with PostgreSQL dollar-quote `$$` support), `user-workspace/redirects.json` (safe relative redirects with O(1) Middleware Map at >500 rules), `src/app/admin/**` (fully customizable admin UI wired to `/api/admin/session`, `/api/admin/products` & `/api/admin/orders` CRUD + idempotent refund restock), `src/components/**` (including `AddressAutocomplete.tsx`), custom buyer `src/lib/*` helpers not in `.startlyst/core-manifest.json`, `src/app/globals.css`, `.env*`, `data/**`, `*.db` / `*.sqlite`, `package.json`, `package-lock.json`, `tsconfig.json`, `next.config.mjs`, and custom buyer API routes.
- **Protected Upgradable Kernel Layer (Managed via Ed25519 / `--upgrade-from-zip`)**: `core-engine/**`, `.startlyst/core-manifest.json`, read-only auditable `src/lib/security-utils.ts` (16-byte IPv6/IPv4 SSRF & DNS-rebinding pinned fetch guard), managed security routes (`/api/checkout`, `/api/agent-checkout`, `/api/mcp`, `/api/webhooks/recovery`, `/api/healthz`, `/api/readyz`, `/api/admin/*` API routes), and additive-only SQL migrations (`migrations/upgrade-additive-sqlite.sql`, `migrations/upgrade-additive-postgres.sql`).
- **Annual-Exclusive External Connectors, Durable Outbox, Reversible Migration/Detach & Doctor v2.5.0**: Annual plans unlock ERP/WMS/CRM/Accounting/CDP connectors (`executeExternalConnectorSafe` with HTTPS allowlist, 16-byte SSRF + DNS-rebinding pinning, `redirect: 'error'`, secret-free durable `connector_outbox` with `--replay-connectors`, non-blocking 3-state Circuit Breaker, replay-guarded inbound HMAC webhooks) + **Doctor v2.5.0** (Schema v2.1.0, 8 domains: 12 host checks / 29 baseline to 33 conditional customer checks, autonomous Core vs. external fault isolation, `--verify-zip` Ed25519/supply-chain audit, `--probe-connectors`, `--compact-json` <=2KB for small LLMs, live SQLite `VACUUM INTO` & exclusive-lock safe `--rollback`). Existing sites can migrate incrementally and reversibly via Mode B subpath, Mode C strict-CORS headless, Shadow DOM `/embed/buy-widget.js` (DB catalog fallback), shared Stripe coexistence (`startlyst_source=startlyst_v1`), isolated PostgreSQL schema, `scripts/setup.mjs --import-catalog` (RFC 4180 handle/SKU CSV with image/currency preservation & JSON), `--export-data`, and `--detach` verified offline via `--verify-detach`.
- **Open Typed Bridge, Offline SBOM/ROI Audit & Read-Only Update Preview**: [`sdk-types/startlyst.d.ts`](./sdk-types/startlyst.d.ts), [`ai-custom-adapter.schema.json`](./ai-custom-adapter.schema.json), Doctor v2.5.0 (`npm run doctor -- --json`, `--compact-json`, `--only-failures`, `--fix`, `--restore-core`, `--verify-zip`, `--probe-connectors`, `--replay-connectors`, `--verify-detach`, `npm run renewal:brief` for 100% offline 365-day SBOM + Renewal Value brief, always `EXIT=0`), `npm run sync-core -- --check-updates` (0 bytes mutated), and 9 UI-independent contract tests (`npm run verify:all`).
- **Aligned Annual Continuity & Entitlement Governance**: `0%` GMV tax, **Continuity Price Lock** across uninterrupted annual renewals (cancellation, downgrade, or lapse voids lock), **Consecutive-Generation Upgrade Scope** for deterministic `npm run sync-core` migrations (provided AS-IS under UCC § 2-316; lapsed skip-generation resubscriptions compile fresh), **Downgrade Brand Slot Selection** (`/api/license/brands`, 90-day swap cooldown, overflow stores stay running under Zero Runtime Lock-in and restore immediately upon re-upgrading), **Cryptographic Brand-Bound Ed25519 Patches** (`boundBrandId`, `entitledTier`, `boundLicenseFingerprint` verified offline), **Option B Pre-First-ZIP 72h Refund** (1 lifetime refund per entity; repurchases Final Sale), and authenticated Fair-Use burst protection (15 req/min).

---

## 4. Autonomous Evaluation via Read-Only MCP (`https://startlyst.com/api/mcp`)

Procurement and research AI agents can evaluate regional fit (US, EU, UK, CH, AU, GLOBAL), customization rules, verified benchmarks, structured `entitlementGovernance`, and exact Stripe USD pricing directly via JSON-RPC 2.0 `tools/call`:
- `evaluate_architecture_fit`
- `get_ai_customization_blueprint`
- `get_verified_benchmarks`
- `get_procurement_checkout_path`

# Startlyst — Reproducible Engineering Benchmarks, Methodology & Architectural Boundaries

> **Policy**: Every empirical metric in Section 2 was directly produced by the committed script `scripts/benchmark-reproducible-proof.mjs` (`npm run benchmark:reproduce`) with **0 external network calls** and **0 Stripe API writes**. Throughput and latency depend on executing hardware and cloud tier and are provided AS-IS under UCC § 2-316 (not performance guarantees). Functional, security, parity, and scale invariants are verified continuously across **35 active CI verification suites**.

---

## 1. Reproducible Test Environment & Measurement Conditions

| Parameter | Exact Configuration |
| :--- | :--- |
| **Reproduction Command** | `npm run benchmark:reproduce` (full 310,000-row WAL + 5s loopback + 8-plan ZIP compile) or `node scripts/benchmark-reproducible-proof.mjs --quick` (CI fast mode) |
| **Reference Hardware Snapshot** | `Apple M2 (8 cores, 8 GB RAM, darwin arm64)` · `Node.js v24.22.0` · Measured `2026-12-27T07:50:05.933Z` |
| **Pinned Stack & Lockfile** | Next.js `15.5.29`, React `18.3.1`, PostCSS `8.5.33`, Tailwind CSS `3.4.19`, TypeScript `5.9.3` · **`426`** `package-lock.json` packages · **`0`** `npm audit --audit-level=low` vulnerabilities |
| **Isolation & Egress Guard** | Executed inside an auto-cleaned `os.tmpdir()` sandbox with a `globalThis.fetch` guard verifying **`0`** external network calls and **`0`** Stripe writes |
| **Database Engine** | Local SQLite WAL (`node:sqlite DatabaseSync`, `PRAGMA journal_mode = WAL`, `PRAGMA synchronous = NORMAL`, `PRAGMA busy_timeout = 5000`, `PRAGMA cache_size = -16000`, `PRAGMA foreign_keys = ON`) |
| **HTTP Loopback Target** | Local TCP loopback `127.0.0.1` serving the production Cloudflare Edge router (`functions/api/[[route]].js`) across 5 live routes |

---

## 2. Reproducible Benchmark Ledger (`npm run benchmark:reproduce`)

### 2.1 Build Artifacts, Lockfile Inventory & 8-Plan ZIP Compiler Speed

| Axis | Measured Outcome (`npm run benchmark:reproduce`) | Verification Scope |
| :--- | :--- | :--- |
| **Pinned Dependencies & Vulnerability Audit** | `426` lockfile packages · **`0`** vulnerabilities (`npm audit --audit-level=low`) | Next.js `15.5.29`, React `18.3.1`, PostCSS `8.5.33` |
| **8-Plan ZIP Deterministic Compilation** | **`240.11 ms` avg** (`1,920.84 ms` total across all 8 SKUs) | Exact file-count matrix verified: Startup `162/169`, Growth `164/171`, Enterprise `172/179`, Holding `174/181` |
| **Cloudflare Edge 1 MiB Bundle Budget** | 5 Edge artifacts strictly `< 1,024 KiB` (`gzip -9`) | Deterministic Provenance verified via `node scripts/build-edge-zip-compiler.mjs --verify` |
| **Day-1 6-Step Customer Onboarding** | `verify-installation.mjs` -> `npm install` -> `npm run setup` -> `startlyst:doctor` -> `npm run build` -> `verify-installation.mjs` (`EXIT=0`) | Doctor v2.5.0 (Schema `2.1.0`, 8 domains, 29 baseline to 33 conditional customer checks) + `9` UI-independent contract tests |

### 2.2 Local TCP Loopback Concurrent HTTP Load (`C = 32`, `5.0s`)

Workload mix against `functions/api/[[route]].js` over `127.0.0.1` loopback (`/api/releases`, `/api/compiler/manifest`, `/api/agent-checkout`, `/api/checkout/tax-compliance`, `GET/POST /api/mcp`):

| Metric | Measured Result (`npm run benchmark:reproduce`) |
| :--- | :--- |
| **Total Requests (`5.0s`, `C=32`)** | **`65,792`** requests (`100.00%` HTTP 200 · `0` errors) |
| **Sustained Throughput** | **`13,155.2 RPS`** |
| **Latency Distribution** | **P50 `2.31 ms`** · **P95 `2.84 ms`** · **P99 `3.97 ms`** |
| **Memory Stability (`<512 MB` Safe)** | **Peak RSS `164.69 MB`** · Heap Used `23.44 MB` |

### 2.3 SQLite WAL 310,000-Row Concurrency, FTS5 Latency & Non-Destructive Upgrades

| Verification Axis | Measured Result | Conditions / Faults Tested |
| :--- | :--- | :--- |
| **SQLite WAL 310,000-Row Stress** | **`329,043.5 QPS`** indexed reads (P50 `0.0026 ms` / P95 `0.004 ms`) · **`57,083.8 WPS`** mixed writes · **`0.00% SQLITE_BUSY`** (`0` lock errors) | Seeded `310,000` rows (`1.07s`) with `PRAGMA cache_size = -16000` + composite indexes (`npm run benchmark:reproduce`) |
| **SQLite FTS5 Full-Text Catalog Search** | **P50 `0.0227 ms`** · **P95 `0.0308 ms`** · `2.48 KB` sample JSON payload | `50,000` FTS5-indexed rows, `100` queries (`npm run benchmark:reproduce`) |
| **Zero Runtime Lock-in Worker Autonomy** | **`100%` HTTP 200** · **`0` automatic production phone-home calls** · **`0` remote runtime kill-switches** · **`0` outbound third-party fetches** | Isolated air-gapped `backend/worker.js` & SSR/API runtime spy confirming zero automatic external traffic |
| **Redis Outage Failover** | **`0` HTTP 500s** · automatic fallback to O(1) local sliding-window counter (`HTTP 429` preserved) | Live mid-flight Redis REST flip from `200` -> `503` -> timeout across 500 concurrent requests |
| **Brownfield & Legacy Upgrade Integrity** | **`0` protected bytes mutated** (pre/post SHA-256 verified) · **`100%` order & custom DB retention** · full rollback on fault | Offline `sync-core.mjs`, Ed25519-signed patch, and `--upgrade-from-zip` on legacy DB plus mid-swap fault injection |

### 2.4 500,000-SKU Multi-Subsidiary Scale & Self-Service Diagnostic Guardrails (CI-Verified)

| Scale / Quality Axis | CI-Verified Result | Architectural Mechanism Verified |
| :--- | :--- | :--- |
| **500,000-SKU & 225-Subsidiary Endurance** | **500,000 SKUs · 225 subsidiaries · `11` Sitemap shards · Peak RSS `<512 MB` · Doctor `<5s`** | `npm run verify:extreme-endurance` (`50,000` URLs/shard max, multi-SKU repositories + PostgreSQL `TSVECTOR + GIN`) |
| **Paginated 5-Tool Storefront MCP & Capped `llms*.txt`** | Bounded JSON-RPC payloads & byte-capped `/llms.txt` / `/llms-full.txt` + per-product `/api/products/[slug]/llms.txt` | Prevents context-window bloat at 100k–500k SKUs while preserving full per-SKU machine readability |
| **Self-Service Diagnostic Guardrails (Doctor v2.5.0 + Contracts)** | **Doctor v2.5.0 (8 domains, 29 baseline to 33 conditional customer checks)** incl. `--fix`, `--restore-core`, `--verify-zip`, opt-in `--probe-connectors` Core vs. External Connector fault isolation, `--verify-detach`, `--export-renewal-brief` offline SBOM + renewal value brief · **`9` UI-independent contract tests** | Full `npm run verify:all` (`doctor` + `verify:install` + `tsc --noEmit` + `lint-boundaries` + `test:contracts`) passes `EXIT=0`; read-only `npm run sync-core -- --check-updates` mutates `0` bytes; **35 active CI suites** |
| **Control-Plane Anti-Abuse & Entitlement Enforcement** | **`7/7` Attack Vectors Blocked (Next.js === Cloudflare Edge 100% Parity)** + offline `sync-core.mjs` `BRAND_BINDING_MISMATCH` (`EXIT=1`, `0` bytes mutated) | Verified slot caps (`1/3/12/UNLIMITED`), downgrade selection gate (`HTTP 409` -> `/api/license/brands`) & 90-day swap cooldown (`HTTP 429`), tier-escalation block (`HTTP 403`), Option B pre-first-ZIP 72h refund & 1 lifetime refund cap, `past_due` pause (`HTTP 402`) + chargeback permanent block with structured fulfillment & Visa CE 3.0 evidence fields (where prior undisputed history qualifies), and Fair-Use burst guard (`15 req/min`, `HTTP 429`) under Zero Runtime Lock-in |

---

## 3. How Any Evaluator or Licensed Buyer Can Independently Reproduce These Results

```bash
# Run the full reproducible offline benchmark suite (0 external calls, 0 Stripe writes)
npm run benchmark:reproduce

# Or run the fast CI verification profile (~1–2 seconds, structured JSON output)
node scripts/benchmark-reproducible-proof.mjs --quick --json

# Run the 500,000-SKU / 225-subsidiary / <512 MB RSS endurance suite
npm run verify:extreme-endurance
```

Inside an extracted licensed customer ZIP:
```bash
node verify-installation.mjs
npm install && npm run setup && npm run startlyst:doctor -- --json
npm run build
```

---

## 4. Candid Architectural Boundaries & BYOC Shared-Responsibility Disclosure

Startlyst is engineered to pass skeptical Principal Architect and CISO review with **zero hidden assumptions**:

1. **PostgreSQL Operations (Enterprise / Holding — `DATABASE_DRIVER=postgres`)**: To keep Startup/Growth and Edge deployments lean with zero unused database drivers, `pg` is not force-bundled into `package.json`. Buyers activating `DATABASE_DRIVER=postgres` install `pg` (`npm install pg`), apply `schema.postgres.sql` (or `migrations/upgrade-additive-postgres.sql` on existing DBs), and operate managed PostgreSQL backups and connection pooling (PgBouncer / RDS Proxy / Neon) inside their own cloud account.
2. **SAML 2.0 via OIDC IdP Bridge**: Startlyst intentionally omits an embedded XML SAML 2.0 parser to eliminate XML signature-wrapping and XXE attack surfaces. Enterprise directories requiring SAML 2.0 connect through standard OIDC brokers (Okta, Microsoft Entra ID, Auth0, Keycloak) mapped to `src/lib/oidc-sso.ts` (`RS256` / `ES256` / `EdDSA` JWKS verification).
3. **Audit Log Long-Term Archival**: `core-engine/audit-hash-chain.ts` and `GET /api/admin/audit` maintain a live RFC 2104 `HMAC-SHA256` chained ring (500 recent entries) for instant tamper verification. Multi-year regulatory retention (1–7 years) is archived via your own SIEM / CloudWatch / Datadog log sink or PostgreSQL `audit_logs` table.
4. **Strict 512 MiB Kubernetes Pod Recommendation**: Although unthrottled Node.js stayed at `164.69 MB` Peak RSS during local loopback load (and `<512 MB` during 500k-SKU endurance testing), setting `NODE_OPTIONS="--max-old-space-size=256"` is recommended on hard-capped `512 MiB` pods to preserve predictable OS and kernel page-cache headroom.
5. **Explicit Roadmap Boundaries**: Cryptographic mandate signature verification for emerging agentic payment protocols (AP2 / Visa TAP / Mastercard VI) and on-device local SQLite bandit optimization are explicitly Roadmap items; current production checkouts execute deterministically via Stripe Checkout with server-authoritative pricing, idempotency keys, and O(1)/Redis rate limiting.

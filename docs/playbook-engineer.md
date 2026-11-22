# PayRekha for engineers — the technical playbook & FAQ

_For the engineer asked to evaluate, integrate or operate PayRekha: what
it actually is, the data each stage needs from you, every API it exposes,
and honest answers to the questions that come up in the first technical
review. Pair it with the [OpenAPI contract](api/openapi.yaml) — this doc
explains the *why*, the contract is the wire truth._

## Contents

- **Run it first:** [§0 — the 30-minute hands-on path](#0-if-you-have-30-minutes-run-it-before-you-read-the-rest)
- **Foundations:** [§1 what it is](#1-what-it-is-technically) · [§2 the mental model](#2-the-mental-model--two-keys-one-verdict-pipeline) · [§3 vocabulary](#3-vocabulary-youll-see-everywhere)
- **Integrating:** [§4 staged adoption](#4-the-staged-adoption-path--what-each-stage-needs-from-you) · [§5 the API surface](#5-the-complete-api-surface) · [§6 configuration](#6-configuration-reference) · [§7 the signing spec](#7-the-signing-spec--for-whoever-implements-intent-signing) · [§8 data requirements](#8-data-requirements--the-complete-checklist-by-stage)
- **Operating:** [§9 topologies & state](#9-deployment-topologies-and-state) · [§10 observability](#10-observability--what-lands-in-your-stack) · [§11 security properties](#11-security-properties-worth-verifying-yourself) · [§12 failure behaviour](#12-when-things-fail--the-30-second-version)
- **Answers:** [§13 the FAQ](#13-the-faq--every-question-your-engineer-friend-already-asked) — [A · product](#a-what-is-this-thing-really) · [B · integration & APIs](#b-integration--apis) · [C · data & privacy](#c-data--privacy) · [D · runtime behaviour](#d-runtime-behaviour--correctness) · [E · security & trust](#e-security--trust-questions-engineers-actually-ask) · [F · ops & production](#f-ops-scale--production) · [G · honest limitations](#g-the-honest-limitations--ask-these-before-you-adopt)
- [§14 the one-paragraph summary](#14-the-shortest-honest-summary-for-your-design-doc)

_Read it linearly if you're evaluating; jump straight to §13 if you already have questions._

---

## 0. If you have 30 minutes, run it before you read the rest

Everything below is verifiable on a laptop, today:

```bash
npm ci && npm run demo          # the full attack chain against a fake NBFC — 8 steps, ₹0 leaves
npm run init                    # wizard → complete shadow stack (config, compose, .env, issuer keys)
cd <out-dir> && docker compose --env-file .env up -d
curl localhost:8080/readyz
open http://localhost:8080/console   # the built-in triage UI
```

Then the 12-check proof: `npm run verify:deploy -- --url http://localhost:8080 --api-key … --read-key … --admin-key …`. That is the entire integration surface — a JSON-over-HTTPS API and a signing spec. The rest of this document is the long version.

## 1. What it is, technically

PayRekha is an **open-source payout firewall**: a deterministic rules engine plus a small HTTP gateway that answers `ALLOW` / `REVIEW` / `BLOCK` for every payout attempt, _before_ the money rails are called. It is built for the CERT-In CIAD-2026-0058 ("CRAFTY FALCON") intrusion pattern — attackers inside your network calling your **own** payout APIs with **valid** credentials.

The properties that matter to an engineer:

- **In-process and in-VPC.** A TypeScript library (`@payrekha/core` + `@payrekha/rules`, zero runtime dependencies, zero network calls — CI checks both) plus a stateful gateway (`@payrekha/gateway`). There is no hosted service and nothing phones home.
- **Deterministic, not ML.** A fixed rule chain fires in order with named thresholds you configure. Every verdict lists the rule IDs, plain-words reasons with ₹ amounts, and structured evidence. A rule that throws is isolated and the verdict is marked `degraded` — never a silent `ALLOW`.
- **Fast.** Measured p99 ≈ 19 µs in-process, ≈ 0.7 ms through the gateway on loopback (`npm run bench`, `npm run loadcheck`). Same order as a Redis call.
- **Shadow-first.** The default mode cannot block anything. Enforcement is a per-payout-kind config change you make deliberately, later.
- **Maturity is alpha** (`0.1.0-alpha.2`). The engine is tested and hardened; the thresholds have not met _your_ traffic yet — which is exactly why shadow mode exists.

```
LOS / recon / approver ──signs──▶ intent (Ed25519, ceiling, expiry, beneficiary)
        │
payout caller ──▶ Envoy ext_authz (or SDK) ──▶ PayRekha ──▶ ALLOW/REVIEW/BLOCK
                      │                            │
                fail-closed at proxy        decision log JSONL/CEF ──▶ SIEM
                                            /metrics ──▶ Prometheus
                                            signed webhook ──▶ SOAR
        └── only if ALLOW ──▶ bank / NPCI rails
```

## 2. The mental model — two keys, one verdict pipeline

Your current payout stack asks one question: _"is this a valid credential?"_ PayRekha adds a second: _"was this payout ever decided?"_

- **Key 1 — deciding.** Your system of record (LOS sanctions the loan, reconciliation settles the merchant, the withdrawal approver clears the withdrawal) signs an **intent**: this kind, this amount ceiling, this beneficiary, valid between these times, this many uses.
- **Key 2 — moving.** Whatever calls the payout API must present a matching `intentId`. A stolen payout credential without an intent goes nowhere — the attacker can be inside with your real production key and the money still doesn't leave.

**Every evaluation runs the same pipeline:**

1. **Shape check** — malformed input → `REVIEW` with `degraded: true`. Never a silent ALLOW.
2. **Retry dedupe** — same `payoutId` gets the same stored verdict (`deduped: true`); a `payoutId` is bound to one intent for life.
3. **Rules in order** — canaries and origin first, then the intent binding (signature, kind, window, ceiling, beneficiary, uses, approvals), then behaviour (probe, cooling, velocity, band, feed, attestation, calendar). First `BLOCK` short-circuits; otherwise the worst verdict wins.
4. **Mode applied** — the verdict is translated into `effectiveAction`:

   | Mode               | Verdict BLOCK                     | Verdict REVIEW                 | Verdict ALLOW |
   | ------------------ | --------------------------------- | ------------------------------ | ------------- |
   | `shadow` (default) | ALLOW (real verdict logged)       | ALLOW (logged)                 | ALLOW         |
   | `advise`           | DECLINE reported — caller decides | HOLD reported — caller decides | ALLOW         |
   | `enforce`          | DECLINE (ext_authz answers 403)   | HOLD (403)                     | ALLOW         |

5. **Alert state** — `NORMAL` → `HOLIDAY` (automatic, from the calendar/weekend/night windows; thresholds multiply down ×0.5) → `HIGH_ALERT` (canary trip, burst of blocks, or manual; ×0.25 and every kind requires an intent). **HIGH_ALERT never expires on its own** — only an authenticated admin reset clears it, and the reset is audited.

## 3. Vocabulary you'll see everywhere

| Term                           | What it is                                                                                                                                               |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Intent`                       | Signed authorization for money to move — `{intentId, kind, maxAmountPaise, beneficiaryRef, maxUses, notBeforeMs, expiresAtMs, issuer, keyId, signature}` |
| `payoutId`                     | Your idempotency key. Retries with the same id replay the stored verdict                                                                                 |
| `beneficiaryRef`               | `hb1_` + base64url(HMAC-SHA256(hash key, normalised identifier)). Raw account/IFSC/VPA/mobile/address are hashed at the edge and never stored or logged  |
| `kind`                         | `LOAN_DISBURSAL`, `PA_SETTLEMENT`, `REFUND`, `VDA_WITHDRAWAL`, `VENDOR_PAYOUT`, `VERIFICATION`                                                           |
| `channel`                      | `IMPS`, `NEFT`, `RTGS`, `UPI`, `INTERNAL`, `CRYPTO`                                                                                                      |
| `sourceKeyId`                  | Which API key called — bound to the PayRekha API key id (evaluate path) or asserted by the edge (ext_authz path). Never trusted from the request body    |
| `origin`                       | `prod` / `nonprod` — a property of the _key_ or the Envoy route, not the caller's claim                                                                  |
| `verdict` vs `effectiveAction` | What the rules decided vs what happened once the mode was applied. In shadow a `BLOCK` verdict still `ALLOW`s                                            |
| `degraded`                     | Coverage was incomplete (malformed input, rule error, clock skew) — a triage signal, never silently swallowed                                            |
| `riskScore` (verdict field)    | Deterministic 0–1 triage score derived from the strongest hit. Not an ML confidence                                                                      |
| Roles                          | `evaluate`, `outcomes`, `intents`, `mint`, `read` — role-scoped API keys; admin is a separate token                                                      |
| `HIGH_ALERT`                   | Global incident posture; persists across restarts; every payout then needs an intent                                                                     |

Amounts are **integer paise** — a float amount is rejected, never rounded. Times are **epoch milliseconds**; calendar logic is IST.

## 4. The staged adoption path — what each stage needs from you

Four stages, each safer than the next, each reversible. In parallel runs the **intent tier ladder** (who signs intents). Most teams spend week 1 on stages 0–1 and weeks 2–3 on 2–3.

| Stage           | What runs                                    | Data you must supply                                                  | Integration effort         | What it can break                      |
| --------------- | -------------------------------------------- | --------------------------------------------------------------------- | -------------------------- | -------------------------------------- |
| **0 · Replay**  | `npm run replay` on a laptop                 | Last month's payout export (CSV/JSON) + `map.json`                    | ~30 min, no integration    | Nothing — reads a file                 |
| **1 · Shadow**  | Gateway + edge filter                        | 5–6 secrets, `payrekha.json`, `extAuthz.mapping` for your payout JSON | ~1 eng-day, no code change | Nothing — cannot block by construction |
| **2 · Advise**  | `POST /v1/evaluate` from your payout service | One HTTPS call + intent signing via mint/SDK                          | ~10 lines + one call       | Nothing — verdicts are advisory        |
| **3 · Enforce** | `modeByKind` per payout kind                 | Tuned thresholds, runbooks, drills green                              | Config change only         | Only what you turn on                  |

### Stage 0 — Replay: prove it on your own history first

Export payouts from your ledger (CSV or JSON). No intents needed — **intent-less mode** still runs behaviour, environment and settlement rules.

**Data required (map your columns in `map.json`):**

| Field                               | Required    | Notes                                                             |
| ----------------------------------- | ----------- | ----------------------------------------------------------------- |
| `payoutId`                          | ✅          | Unique transaction ref — dedupe depends on it                     |
| `kind`                              | ✅          | Map your product codes to the six kinds                           |
| `amountPaise` or `amountRupees`     | ✅          | Rupees (≤2 dp) convert exactly; never floats                      |
| `timestamp`                         | ✅          | Bare `YYYY-MM-DD HH:mm:ss` read as IST                            |
| `account`+`ifsc` or `vpa`           | recommended | Beneficiary — hashed with a throwaway key per run                 |
| `sourceKeyId`                       | recommended | Which of your API clients called — drives velocity + origin rules |
| `merchantId`, `channel`, `intentId` | optional    | PA settlements, rail, and the intents-joined run                  |

```bash
npm run replay -- --payouts ledger.csv --map map.json --out out/
# → out/report.html (self-contained) + out/report.json
```

Read the **false-positive review list** first — those single-rule REVIEWs are your tuning backlog. A second run with `--intents intents.csv` (your LOS export) should collapse the REVIEW count to real anomalies. The report also emits a `suggested.config` to start tuning from.

### Stage 1 — Shadow at the edge: live verdicts, zero code change

Put the edge filter in front of your payout API — Envoy `ext_authz`, NGINX `auth_request`, Kong plugin, Istio, Traefik forwardAuth, AWS API Gateway Lambda authorizer, or Apigee ([stack matrix](compatibility.md)). In shadow it always returns 200 and the payout proceeds unchanged; every would-be verdict is logged.

**You supply:**

- **Secrets** (`.env`): `PAYREKHA_API_KEYS`, `PAYREKHA_ADMIN_KEY`, `PAYREKHA_HASH_KEY`, `PAYREKHA_STATE_KEY`, `PAYREKHA_EXT_AUTHZ_KEY` — generate each with `openssl rand -hex 24`.
- **`payrekha.json`**: `firewall.mode: "shadow"`, thresholds (kit presets exist for lender/PA/PSP/crypto), `calendarFile`, `extAuthz.mapping` telling it where `payoutId`/`amountPaise`/`kind`/`beneficiary`/`intentId`/`channel`/`sourceKeyId` live in _your_ payout JSON.
- **One honest routing decision**: payout traffic goes through the proxy. Validate your mapping before traffic with `node scripts/check-mapping.mjs --file sample-payout.json --headers "x-payout-kind=…,x-client-id=…"` — it prints what resolves, what's missing and why.
- `sourceKeyId` must be **asserted by the proxy** (`headers_to_add` / auth-derived), never forwarded from the client — boot refuses `body.`/`query.` sources for it outright.

`npm run init` generates this whole stack (config, compose, `.env`, issuer keys, calendar) in one step. Watch `decisions.jsonl` and Grafana for a week.

### Stage 2 — Advise: the SDK call + intents come alive

Your payout service calls `POST /v1/evaluate` inline (or your framework's shipped middleware — Express `payrekhaMiddleware`, Spring `@PayrekhaCheck`), sees the real verdict, and decides what to do with it. Simultaneously your system of record starts producing intents — pick a tier:

| Tier                 | Who signs                                                                   | Effort                                                  | Use for                                                  |
| -------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------- |
| **1 · Managed mint** | The gateway (`PAYREKHA_MINT_KEY`)                                           | One `POST /v1/intents/mint` before each payout          | Pilots, low-risk kinds, proving the machinery            |
| **2 · SDK-signed**   | Your system of record holds an Ed25519 key                                  | ~10 lines: hash beneficiary → sign → `POST /v1/intents` | Most production deployments                              |
| **3 · KMS/HSM**      | AWS KMS / GCP KMS / Azure KV / Vault / PKCS#11 via `@payrekha/client/kms`   | Same payload, key never leaves custody                  | Regulated lenders, banking rails                         |
| **0-code connector** | A bridge turns your LOS's existing approval events into mint/register calls | `docker run` a connector + field-map JSON               | Event-driven stacks (Kafka/SQS/webhook/RabbitMQ/Kinesis) |

Flip `firewall.requireIntent` on per kind while still in shadow — every payout arriving without an intent shows up as an `intent.missing` would-block in the decision log and console, so coverage is measurable honestly before it can hurt anyone. Aim for ≥99% coverage before advise→enforce.

### Stage 3 — Enforce, one kind at a time

```json
{ "firewall": { "mode": "advise", "modeByKind": { "LOAN_DISBURSAL": "enforce" } } }
```

Or at runtime: `PUT /v1/state {"mode":"enforce","kind":"LOAN_DISBURSAL","actor":"…","reason":"…"}` (admin token, audited). Start with the kind with the cleanest intents. At the edge, `failure_mode_allow: false` (fail closed) is the production posture. Work the [production checklist](production-checklist.md) top to bottom — it's the same doc your auditor will ask about.

### The intent tier ladder — move up, never sideways

Mint is the honest on-ramp, not the end state: it moves signing power onto the gateway host, collapsing "two keys must collude" to "one host must hold". Acceptable for shadow/advise ramps and low-value kinds; not for `VDA_WITHDRAWAL` or high-value enforcement at scale. The graduation path per kind: shadow with verdicts reviewed ≥1 week → `requireIntent` on (still shadow) → external signing live → mint-role keys revoked → enforce.

## 5. The complete API surface

All endpoints live on one listener (`PORT`, default 8080). Auth is `Authorization: Bearer <key>`; keys are role-scoped via `PAYREKHA_API_KEYS`. Full schema: [api/openapi.yaml](api/openapi.yaml), kept honest in CI by `npm run check:openapi`.

| Endpoint                     | Role                    | Purpose                                                                   |
| ---------------------------- | ----------------------- | ------------------------------------------------------------------------- |
| `POST /v1/evaluate`          | `evaluate`              | Score one payout → verdict (always 200; act on `effectiveAction`)         |
| `POST /v1/intents`           | `intents`               | Register externally-signed intent(s) — object or array                    |
| `POST /v1/intents/mint`      | `mint`                  | Gateway builds+signs+registers an intent for you (Tier 1)                 |
| `GET /v1/intents/{id}`       | `read`                  | Intent state: issuer, window, uses, remaining paise (no signature)        |
| `POST /v1/outcomes`          | `outcomes`              | Report `settled`/`failed`/`reversed` — bound to the evaluating key        |
| `GET /v1/decisions`          | `read`                  | Last 1000 verdicts, filterable — the triage ring                          |
| `GET /v1/audit`              | `read`                  | Admin/lifecycle audit trail                                               |
| `GET /v1/state`              | `read`                  | Mode, alert state, rule list                                              |
| `PUT /v1/state`              | admin                   | Change mode globally/per-kind; raise/reset HIGH_ALERT (`reason` required) |
| `POST /v1/canaries`          | admin                   | Plant trap beneficiaries / key ids / intent ids                           |
| `DELETE /v1/issuers/{keyId}` | admin                   | Revoke a signing key at runtime (`reason` required)                       |
| `POST /ext_authz/{path}`     | `x-payrekha-key` header | Envoy ext_authz check — 200 with verdict headers, or 403 in enforce       |
| `GET /console`               | —                       | Built-in triage UI (data calls still need a `read` key)                   |
| `GET /healthz` `/readyz`     | —                       | Liveness / readiness (503 until state loads)                              |
| `GET /metrics`               | `read`                  | Prometheus exposition                                                     |

### POST /v1/evaluate — the call your payout service makes

```json
POST /v1/evaluate                     Authorization: Bearer <evaluate-role key>
{
  "payoutId": "p-991",                              // required — your idempotency key
  "kind": "LOAN_DISBURSAL",                         // required
  "amountPaise": 24000000,                          // required — integer paise
  "intentId": "loan-88213",                         // the intent you're claiming
  "beneficiary": { "account": "000123456789", "ifsc": "HDFC0001234" },
  "channel": "IMPS",
  "merchantId": "merch-1",                          // PA settlement scoping — untrusted input, pin with gateway.merchantScope
  "riskScore": 0.2,                                 // optional upstream signal — can only tighten, never loosen
  "externalVerdict": "review", "externalSource": "feedzai",
  "clientAttested": true                            // asserted by YOUR attestation check, never forwarded from the app
}
```

Response (always 200):

```json
{
  "decisionId": "d-…",
  "payoutId": "p-991",
  "verdict": "BLOCK",
  "effectiveAction": "ALLOW", // shadow mode
  "mode": "shadow",
  "alertState": "NORMAL",
  "riskScore": 1.0,
  "degraded": false,
  "deduped": false,
  "hits": [{ "rule": "intent.missing", "verdict": "BLOCK", "reason": "no intent on a kind that requires one", "evidence": {} }],
  "elapsedMicros": 21
}
```

Send either `beneficiary` (raw — hashed at the gateway edge) or a pre-hashed `beneficiaryRef`. `timestampMs` from you is evidence only — the gateway stamps server time and keeps yours as `clientTimestampMs`; a claim outside `firewall.maxTimestampSkewMs` degrades to REVIEW (`time.skew`).

### POST /v1/intents/mint — the managed-intent endpoint

This is the lowest-effort adoption tier: the gateway builds the intent, signs it with a configured Ed25519 key, registers it, and hands you the id — your LOS makes one HTTPS call at approval time, no signing code.

```bash
POST /v1/intents/mint               Authorization: Bearer <mint-role key>
{ "kind": "LOAN_DISBURSAL", "amountPaise": 24000000,
  "beneficiary": { "account": "000123456789", "ifsc": "HDFC0001234" },
  "intentId": "loan-007",                            # recommended: use your own id → retries are idempotent
  "subjectRef": "app-55102", "ttlMs": 300000 }
→ 201 { "accepted": true, "intentId": "loan-007" }
```

- **Enablement**: `PAYREKHA_MINT_KEY_ID` (must name an Ed25519 issuer in `issuers[]`) + `PAYREKHA_MINT_KEY` (PKCS#8 base64 or PEM). Boot fails if the pair doesn't verify — a mismatched key can never produce silently-dead mints. Not configured → 503.
- **Idempotent**: pass `intentId`, or identical fields derive the same id — retries collapse to one registration.
- **Guardrails** (`gateway.mint.*`): `defaultTtlMs`/`maxTtlMs` (5 min/24 h), `maxAmountPaise` per minted intent, `mintsPerMinute` (60/key), `modes` (e.g. `["shadow","advise"]` refuses mints while a kind is enforced). A stolen mint key is still bounded by the issuer's allowed `kinds`.
- **Honest trust note**: in this tier PayRekha holds signing power — same exposure class as an HMAC issuer. Fine for pilots; external signing is the end state for enforced money movement. Boot warns; the role should never be bundled with `evaluate`/`intents` on one key.

### POST /v1/intents — register your own signature (Tier 2/3)

Single object or array. `201` all accepted · `207` partial (rejected ids are tombstoned — they can never re-register under the same id) · `422` all rejected · `429` when the key's per-minute verification budget (default 5000) is spent. Verification checks signature, `keyId` against the keyring, and `kind` against the issuer's allowed kinds.

### POST /v1/outcomes — close the loop

`{"payoutId":"p-991","outcome":"failed|reversed|settled"}`. Only the key that evaluated the payout may report on it (denials are audited). `failed`/`reversed` refund the intent's use; `settled` is **final and idempotent** — it tombstones the payoutId so it can never be rebind, and later reports against it are denied.

### POST /ext_authz/{path} — the edge contract

Envoy's `ext_authz` HTTP service. The forwarded request is mapped to a payout via `extAuthz.mapping` (`body.`/`header.`/`query.`/`{"const":…}` sources). Envoy authenticates itself with `x-payrekha-key`; asserts caller identity via `x-client-id` and route origin via the configured origin header. Response: `200` (always in shadow) with `x-payrekha-verdict`, `x-payrekha-action`, `x-payrekha-decision-id`, `x-payrekha-rules`; `403` on HOLD/DECLINE in enforce. Same contract backs NGINX, Kong, Istio, Traefik, AWS API Gateway and Apigee integrations.

## 6. Configuration reference

### `payrekha.json` (`PAYREKHA_CONFIG`) — everything except secrets

```jsonc
{
  "firewall": {
    "mode": "shadow", // shadow|advise|enforce — default shadow
    "modeByKind": { "LOAN_DISBURSAL": "enforce" },
    "requireIntent": { "LOAN_DISBURSAL": true }, // default: every kind
    "requiredApprovals": { "VDA_WITHDRAWAL": { "count": 2, "onInsufficient": "review", "approverIssuers": ["risk-desk"] } },
    "highAlertOnBlocks": { "count": 5, "windowMs": 600000 }, // default 5 blocks / 10 min
    "maxTimestampSkewMs": 300000,
    "multipliers": { "HOLIDAY": { "velocity": 0.5 } },
    "microPaise": 1000,
    "dedupeCapacity": 10000,
  },
  "issuers": [
    // the keyring — public keys only for ed25519
    { "keyId": "los-2026-11", "issuer": "los", "alg": "ed25519", "publicKey": "<spki base64>", "kinds": ["LOAN_DISBURSAL"] },
  ],
  "calendarFile": "config/calendars/india-2026.example.json", // holidays merged into firewall.calendar
  "feedSnapshot": "feeds/mules.json", // operator-loaded fraud feed (hashed refs)
  "rules": {
    // per-rule thresholds — see docs/rules/*.md
    "probe": { "windowMs": 86400000, "largePaise": 1000000, "largeMultiple": 25 },
    "cooling": { "coolingMs": 1800000, "minAmountPaise": 5000000 },
    "velocity": {
      "windowMs": 600000,
      "perSourceKey": { "count": 120, "sumPaise": 250000000 },
      "global": { "count": 2000, "sumPaise": 5000000000 },
      "perSourceKeyOverrides": { "settlement-svc": { "count": 40, "sumPaise": 50000000000 } },
    },
    "origin": { "unknownOrigin": "ignore", "keyOrigins": { "los-uat": "nonprod" } },
    "external": { "reviewScore": 0.7, "blockScore": 0.9 },
  },
  "extAuthz": {
    "origin": "prod",
    "originHeader": "x-payrekha-origin",
    "mapping": {
      "payoutId": "body.request_id",
      "kind": "header.x-payout-kind",
      "amountPaise": "body.amount_in_paise",
      "intentId": "header.x-payrekha-intent",
      "beneficiary": { "account": "body.beneficiary.account_number", "ifsc": "body.beneficiary.ifsc" },
      "channel": "body.mode",
      "sourceKeyId": "header.x-client-id",
    },
  },
  "gateway": {
    "trustClientTimestamp": false, // leave false unless the caller's clock is truly trusted
    "merchantScope": { "pa-key-1": ["merch-a", "merch-b"] }, // pin keys to their merchants (403 outside)
    "mint": {
      "defaultTtlMs": 300000,
      "maxTtlMs": 86400000,
      "maxAmountPaise": 500000000,
      "mintsPerMinute": 60,
      "modes": ["shadow", "advise"],
    },
    "sharedState": { "commitPolicy": "all", "controlPollMs": 2000, "reservationRetentionDays": 90 },
  },
}
```

### Environment variables — all the knobs outside the config file

| Variable                                                                  | Required      | Purpose                                                                                                                                      |
| ------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `PAYREKHA_CONFIG`                                                         | for gateway   | Path to `payrekha.json`                                                                                                                      |
| `PAYREKHA_API_KEYS`                                                       | ✅            | `id:prod\|nonprod[:role+role]:token`, comma-separated. Tokens ≥16 chars, stored as SHA-256, constant-time compared. No roleless keys in prod |
| `PAYREKHA_ADMIN_KEY`                                                      | recommended   | Separate admin token (≥32 in prod) for `PUT /v1/state`, canaries, revocations                                                                |
| `PAYREKHA_HASH_KEY`                                                       | recommended   | Beneficiary hashing key (≥16 bytes); shared with your system of record if it pre-hashes                                                      |
| `PAYREKHA_STATE_FILE` / `PAYREKHA_STATE_PG_URL`                           | one in prod   | Snapshot backend — file (atomic, mode 0600) or Postgres. Setting both is a boot error                                                        |
| `PAYREKHA_STATE_KEY`                                                      | recommended   | ≥32 chars; snapshots stored HMAC'd — tampering fails the load, never silently trusts                                                         |
| `PAYREKHA_STATE_KEY_PREVIOUS`                                             | rotation      | Comma-separated retiring keys that still verify during rotation                                                                              |
| `PAYREKHA_STATE_INTERVAL_MS` / `…_RETRY_MS`                               | —             | Save cadence (5 s) / load retry (5 s)                                                                                                        |
| `PAYREKHA_STATE_PG_TABLE` / `…_NAME`                                      | —             | Table (default `payrekha_state`) / row key (`default`)                                                                                       |
| `PAYREKHA_SHARED_PG_URL` / `…_PREFIX`                                     | active-active | Shared-state backend + table prefix (`payrekha_sa`)                                                                                          |
| `PAYREKHA_MINT_KEY_ID` + `PAYREKHA_MINT_KEY`                              | mint tier     | Managed-intent signing key — both or neither; boot probes it                                                                                 |
| `PAYREKHA_EXT_AUTHZ_KEY`                                                  | edge path     | Shared secret Envoy sends in `x-payrekha-key`                                                                                                |
| `PAYREKHA_DECISION_LOG` / `PAYREKHA_LOG_FORMAT`                           | prod          | Decision log path; `jsonl` (default) or `cef` for ArcSight-style SIEMs                                                                       |
| `PAYREKHA_WEBHOOK_URL` + `PAYREKHA_WEBHOOK_SECRET`                        | optional      | HMAC-signed alert webhooks (HIGH_ALERT enter/clear) — never delays a verdict                                                                 |
| `PAYREKHA_ISSUER_SECRET_<KEYID>`                                          | HMAC issuers  | Secret per HMAC issuer (ed25519 preferred — HMAC gets a boot warning)                                                                        |
| `PAYREKHA_TLS_KEY_FILE`/`CERT_FILE`/`CA_FILE`/`CLIENT_AUTH`/`MIN_VERSION` | optional      | TLS/mTLS on the gateway listener itself (edge termination remains the default)                                                               |
| `PAYREKHA_CONSOLE=off`                                                    | optional      | Disable the built-in console                                                                                                                 |
| `PORT`                                                                    | —             | Listener port, default 8080                                                                                                                  |
| Connectors                                                                | —             | `PAYREKHA_URL`, `PAYREKHA_MINT_TOKEN`, `PAYREKHA_PATH_MAP`, `PAYREKHA_TIMEOUT_S` for the bridge processes                                    |

## 7. The signing spec — for whoever implements intent signing

If your language has no shipped client, the spec is deliberately boring (~100 lines):

- **Payload**: `payrekha-intent-v1\n` + canonical JSON of the intent without `signature`. Canonical JSON = sorted keys, undefined values omitted, numbers must be safe integers (a float amount cannot be signed).
- **Algorithm**: Ed25519 (default — PayRekha stores only public keys, so a breached gateway cannot mint) or HMAC-SHA256 (≥32-char secret, boot warns — anyone holding it can mint).
- **Beneficiary**: `hb1_` + base64url(HMAC-SHA256(hash key, normalised identifier)); account+IFSC, VPA and mobile each normalised before hashing.
- **Conformance**: `clients/vectors/intent-v1.json` is the shared test — JS/TS, Java, Go, Python, .NET produce byte-identical payloads. Shipped signers: `clients/` for JS (`@payrekha/client`), Java (+ `payrekha-spring-boot-starter`), Python, Go, .NET, Ruby, PHP, Rust.
- **Rotation**: `keyId` lets old and new keys verify side by side. `DELETE /v1/issuers/{keyId}` revokes at runtime — every intent it signed fails verification from the next evaluation; the revocation persists in the snapshot. Never reuse a revoked keyId.
- **m-of-n approvals** (ADR 0003): `firewall.requiredApprovals` per kind; the payout cites its `intentId` plus `approvalIds` (≤8) — each must verify, bind the same kind+beneficiary+amount, and come from a _distinct_ issuer. One party can never approve its own request twice.

## 8. Data requirements — the complete checklist by stage

| Stage   | Data you hand over                                                                                                                                               | Form                  | Where it goes                                                                   |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------- |
| Replay  | Payout history: id, kind, amount, timestamp, beneficiary (raw ok — hashed in-memory per run), caller id; optional intents export, channel, merchantId            | CSV/JSON + `map.json` | Your laptop only — `report.html`/`report.json` carry `hb1_` refs, never raw PII |
| Shadow  | Secrets (5–6 generated strings); `payrekha.json` thresholds; `extAuthz.mapping` for your payout shape; holiday calendar; issuer public keys (when intents start) | `.env` + JSON config  | Gateway container in your VPC                                                   |
| Advise  | Same + live `POST /v1/evaluate` per payout; intents via mint or your signer; beneficiary raw-or-hashed per call                                                  | HTTPS JSON            | Gateway in your VPC                                                             |
| Enforce | Same + per-kind mode decision, tuned thresholds, runbooks, drill evidence                                                                                        | Config + ops process  | As above                                                                        |

What it **never** needs: your database access, raw beneficiary identifiers at rest, internet egress, a licence key, or a vendor SaaS account. The system of record never sends the gateway anything more sensitive than `hb1_` refs + signed intents.

## 9. Deployment topologies and state

- **Single active writer** (default): one gateway instance, snapshot to `PAYREKHA_STATE_FILE` or `PAYREKHA_STATE_PG_URL`. A second writer on the same store is fenced by compare-and-set — it refuses to serve rather than split-brain. Helm ships a `standby` deployment at replicas 0 for fast promotion.
- **Active-active** (ADR 0004): `PAYREKHA_SHARED_PG_URL` — replicas commit intent consumption through one Postgres transaction before a non-DECLINE verdict leaves. Three tables: `*_intents` (counters), `*_reservations` (payoutId tombstones + stored verdicts), `*_control` (alert/mode/revocations). `commitPolicy` is the per-kind consistency/latency knob; LB affinity by `sourceKeyId` keeps per-replica heuristics coherent. Rehearse with `npm run drill:shared-state` before trusting it; `scripts/state-to-shared.mjs` handles cutover.
- **State lifecycle**: snapshot every 5 s and on SIGTERM; HMAC-signed; restoring never changes configured mode; `/readyz` and every API return 503 until a snapshot loads — an unreachable store never boots into empty memory. Up to one interval of state can be lost on kill -9 (safe: re-evaluation can never double-spend an intent).
- **Substrates**: Docker (non-root, read-only rootfs, `cap_drop: ALL`), compose, Kubernetes/Helm (PDB, NetworkPolicy, ServiceMonitor, ExternalSecrets), ECS/Fargate terraform module, or bare `node dist/bin.js` (zero runtime deps; Node ≥ 22). Serverless is a deliberate non-fit — the firewall is stateful by design.
- **Size**: ~1 CPU / 512 Mi is the quickstart footprint; run `npm run loadcheck` on production-class hardware and compare with [capacity-envelope.md](capacity-envelope.md).

## 10. Observability — what lands in your stack

- **Decision log** (`PAYREKHA_DECISION_LOG`): one JSONL (or CEF) record per evaluation — verdict, hits, evidence, latency, intent binding, `hb1_` refs only. Plus `type:"audit"` records for every admin/config/canary/outcome action.
- **`GET /v1/decisions` + `GET /v1/audit`**: in-memory rings (last 1000 each) for triage — the durable record is the log/SIEM.
- **`GET /metrics`**: `payrekha_verdicts_total`, `payrekha_rule_hits_total{rule}`, `payrekha_evaluations_total`, `payrekha_deduped_total`, `payrekha_degraded_total`, `payrekha_rule_errors_total`, `payrekha_high_alert`, `payrekha_ready`, `payrekha_state_save_ms_*`, `payrekha_state_save_errors_total`, `payrekha_decision_log_errors_total`, `payrekha_webhooks_total{result}`, `payrekha_shared_*` (active-active). Shipped alerts: `PayrekhaNotReady`, `PayrekhaStateSaveErrors`, `PayrekhaHighAlert` (`deploy/prometheus/alerts.yml`), plus a Grafana dashboard.
- **`GET /console`**: built-in triage UI — HIGH_ALERT panel with reasoned reset, HOLD queue, verdicts timeline, intent lookup, canary registration, audit trail.
- **SIEM**: `deploy/siem/vector.toml` shipper + Splunk/Sentinel/Elastic query packs in `deploy/siem/queries/`; Datadog/OTel/CloudWatch/Loki scrape configs in [observability.md](integrations/observability.md).
- **Webhooks**: HMAC-signed, bounded queue with retries — fire-and-forget, never delays a verdict.

## 11. Security properties worth verifying yourself

Because you'll be asked, and you should check the claims:

- Bearer tokens stored as SHA-256, constant-time compared; admin is a separate token; every state-changing call requires a `reason` and lands in the audit trail.
- `sourceKeyId`, `origin`, `timestampMs` are never trusted from the request body — asserted by the edge or bound to the API key; `merchantId` and `clientAttested` are caller declarations treated accordingly.
- Raw beneficiary identifiers are hashed at the entry edge; the decision log, state snapshot, `/v1/decisions` and metrics carry `hb1_` refs only — the log is DPDP-light by construction ([compliance/dpdp.md](compliance/dpdp.md)).
- Snapshots are HMAC-signed; tampering fails the load. HIGH_ALERT survives restarts; reset needs the admin token and is audited. Restoring a snapshot cannot change the configured mode.
- Core/rules: zero runtime deps, zero network calls (CI-enforced). The only egress the gateway can make is your configured webhook.
- Failures that touch authorization fail closed toward DECLINE — the [failure-mode matrix](failure-modes.md) lists every dependency, the observed behaviour, the metric that fires and the drill that proves it.
- What it does **not** protect: payout paths that bypass the checked route, the edge proxy's own failure mode, Postgres corruption backups, host compromise (keys are files unless you use KMS — [kms.md](kms.md)). State your coverage boundary honestly.

## 12. When things fail — the 30-second version

| Failure                      | What the caller sees                                                                                                                                      |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gateway down at the edge     | Envoy `failure_mode_allow: false` → 403 at the proxy (enforce posture); `true` → traffic passes uninspected (shadow/trial only)                           |
| Gateway down for SDK callers | Client `onUnavailable`: `hold-above:5000000` (default — hold >₹50k, allow smaller), `hold`, or `allow`; fallback verdicts marked `degraded`+`unavailable` |
| Shared store unreachable     | Enforce-mode intents DECLINE with `store.commit-failed`; `/readyz` 503; no allow-on-outage switch exists                                                  |
| Snapshot unreadable/corrupt  | Gateway stays unready, retries — never boots into empty memory, never overwrites a snapshot it couldn't read                                              |
| Decision-log disk full       | Verdicts keep flowing (fire-and-forget); `payrekha_decision_log_errors_total` rises — the audit gap is the real risk                                      |
| Issuer key compromised       | `DELETE /v1/issuers/{keyId}` → its intents fail verification immediately; persists across restarts; propagates to replicas on next commit                 |
| Clock skew                   | Can only cause false declines (`expired`/`time.skew`), never allows outside an intent window                                                              |
| Second writer starts         | CAS fencing — refuses to serve; never two brains                                                                                                          |

## 13. The FAQ — every question your engineer friend already asked

### A. What is this thing, really?

**"Is it a fraud engine?"**
No — it's an authorization layer. Fraud vendors _score_ transactions; PayRekha _authorizes_ them against a signed intent. It accepts upstream risk scores as advisory inputs (`riskScore`/`externalVerdict`) that can only tighten verdicts, so it layers under whatever you already run.

**"Is it an API gateway?"**
No — it sits behind/alongside your existing gateway or proxy. Envoy ext_authz, NGINX auth_request, Kong plugin, a Lambda authorizer, or an SDK call from your payout service.

**"Does it replace our API gateway auth / WAF / IAM?"**
No. Those authenticate the caller and stay necessary. PayRekha asks the orthogonal question they don't: _was this payout decided by a legitimate system of record?_

**"What's the actual product unit — a SaaS?"**
A container/process you run. No hosted service, no phone-home, no licence server. Apache-2.0 — read the engine before you trust it.

### B. Integration & APIs

**"What do I actually have to integrate?"**
Two surfaces: (1) a **check** per payout — either the edge filter (zero code) or `POST /v1/evaluate` (~10 lines); (2) an **intent** per payout — either `POST /v1/intents/mint` (one call, gateway signs) or your own signer registered via `POST /v1/intents`. That's the whole integration.

**"What does the mint endpoint do, and do I have to use it?"**
`/v1/intents/mint` is the managed tier: the gateway builds+signs+registers the intent so your LOS needs only one HTTPS call. It's optional — the stronger end state is your system of record signing Ed25519 intents itself (or via KMS/HSM) and calling `/v1/intents`. Mint is bounded by TTL, amount, rate and mode guardrails, and is the recommended way to _prove_ the pipeline before your LOS team schedules signing work.

**"What does `npm run init` do — is there an init API?"**
It's a local setup wizard (`bin/payrekha.mjs init`), not an API. It asks your segment and signing tier, then writes a complete shadow stack: `payrekha.json` with kit thresholds and fresh Ed25519 issuer keys, a docker-compose with Envoy+Prometheus, `.env` secrets, a holiday calendar and a README-NEXT. Nothing leaves the machine.

**"Is there a POST to initialize or configure it?"**
Boot config is file+env (`payrekha.json` is authoritative). Runtime control is `PUT /v1/state` (mode, HIGH_ALERT — admin + reason), `POST /v1/canaries`, `DELETE /v1/issuers/{keyId}` and `POST /v1/intents`. There's no remote config-push surface to attack — deliberate.

**"Is it REST? gRPC? GraphQL?"**
Plain JSON-over-HTTPS POST/GET/PUT/DELETE, OpenAPI 3.1 specified and CI-checked. No gRPC today (a receiver is a connector away), no GraphQL.

**"How do retries and idempotency work?"**
`payoutId` is the idempotency key — same id replays the stored verdict with `deduped: true`, and a payoutId can only ever bind to one intent. Mint is idempotent by `intentId` or derived id. `/v1/intents` re-registration of a rejected id is tombstoned. Safe to retry everything.

**"What HTTP codes should I handle?"**
`/v1/evaluate` always answers 200 with a verdict — act on `effectiveAction`, not the status. Auth failures: 401 (bad bearer) / 403 (missing role). Mint: 400 bad fields, 422 registered-but-rejected, 503 not configured. ext_authz: 200 or 403 — the proxy maps it to its deny path.

**"Do you have SDKs?"**
Yes — JS/TS (`@payrekha/client`), Java 11+ (+ Spring Boot starter with `@PayrekhaCheck`), Python (stdlib + optional `cryptography`), Go, .NET, Ruby, PHP, Rust — all pass the shared conformance vectors. Express middleware ships in `clients/js/express.js`.

### C. Data & privacy

**"What data do you need, and when?"**
Stage-wise: replay needs a ledger export (ids, amounts, timestamps, beneficiaries, caller ids); shadow needs config + secrets + your payout JSON mapping — no data leaves your VPC ever; advise/enforce need live payout fields at the call site plus intents from the system of record. The full per-stage checklist is §8.

**"Does it store account numbers?"**
No — beneficiary identifiers are HMAC-hashed at the entry edge into `hb1_` refs. Logs, state, metrics and reports carry only those refs. You hold the hash key; rotate it and the refs rotate.

**"Where does the data go? Any cloud call-backs?"**
Nowhere — it runs inside your deployment. Core+rules make zero network calls (CI asserts it). The only outbound the gateway can make is your own configured webhook URL.

**"What PII reaches logs?"**
None raw. `subjectRef` is the only echo of your domain in the decision log — make it your loan/batch id. Error messages name the offending field, never echo its value.

**"DPDP/compliance posture?"**
Hashed-at-edge beneficiary data, no storage of raw identifiers, in-VPC processing — mapped in [compliance/dpdp.md](compliance/dpdp.md) plus RBI IT, RBI PA/PG, PCI-DSS and the BFSI security assessment in `docs/compliance/`.

### D. Runtime behaviour & correctness

**"Latency?"**
p50 ≈ 10 µs, p99 ≈ 19 µs in-process; gateway p99 ≈ 0.73 ms on loopback. Active-active adds one Postgres commit on the verdict path for committed kinds — watch `payrekha_shared_commit_ms` against your budget.

**"What if two payouts race for the same intent?"**
Uses are atomic. Single-node, the ledger serializes them; active-active, the shared-store commit is the linearisable point — `maxUses` can never be exceeded and a payoutId can never bind twice.

**"What happens on restart?"**
The HMAC-signed snapshot restores ledgers, intents, tombstones, canaries and alert state; `/readyz` stays 503 until it loads. Worst case loses one save interval (~5 s) of state — a same-payoutId retry re-evaluates rather than replays.

**"How does dedupe treat a legitimate retry of a DECLINEd payout?"**
It replays DECLINE. A _new_ attempt needs a new payoutId — and if it was genuinely sanctioned, a matching intent will exist.

**"What about clock skew between our LOS and the gateway?"**
Intent windows (`notBeforeMs`/`expiresAtMs`) are checked at evaluation time; skew produces false _declines_, never allows. Caller `timestampMs` is evidence, not input, unless you explicitly set `trustClientTimestamp` for a clock you genuinely trust — and even then `maxTimestampSkewMs` bounds it.

**"Are floats really rejected?"**
Yes — amounts are integer paise end to end (`amountPaise`). A float is a `400`/degraded, never silently rounded. Replay's `amountRupees` mapping converts ≤2-dp rupees exactly.

**"What's a 'degraded' verdict?"**
Coverage was incomplete — malformed input, a rule threw, the calendar file is stale, the store commit failed. Always flagged (`degraded: true`, rule ids in `ruleErrors`/`hits`), never silent, and it adds to `riskScore`. Alert on `payrekha_degraded_total` growth.

**"Holiday/weekend handling?"**
The `calendar.window` rule reads your calendar file + configured weekend/night windows → `HOLIDAY` alert state → velocity and cooling thresholds tighten (×0.5 default). `HIGH_ALERT` is ×0.25 and forces intents on every kind.

**"m-of-n / maker-checker?"**
`firewall.requiredApprovals` per kind: payout must cite `count` distinct-issuer intents (`intentId` + `approvalIds`). `onInsufficient:"review"` holds instead of declining while approver systems onboard; `approverIssuers` restricts whose signatures count. See [ADR 0003](adr/0003-multi-approval-intents.md).

### E. Security & trust questions engineers actually ask

**"If it's just an HTTP service, what stops someone calling it to mint?"**
Role-scoped API keys: a stolen `evaluate` key can't register intents, read state, mint or report outcomes on another key's payouts. The mint key can't register foreign-signed intents. Admin actions need the separate admin token. Boot warns when one key holds `mint` alongside `evaluate`/`intents`.

**"What stops someone bypassing PayRekha entirely?"**
Nothing in software — that's your routing guarantee. Every payout path must go through the checked route; network policy enforces it. PayRekha is honest about this: it protects the path it's on.

**"Can an attacker replay a real intent to their own account?"**
No — intents bind `beneficiaryRef` (`intent.beneficiary-mismatch`), amount ceiling (`intent.amount-exceeds`), window (`intent.expired`), kind (`intent.kind-mismatch`) and use count (`intent.reused`). And a consumed `settled` payoutId can never be rebound.

**"What if our LOS signing key leaks?"**
`DELETE /v1/issuers/{keyId}` revokes it at runtime — its intents fail verification from the next evaluation; the revocation persists and propagates. Rotate by registering the new keyId while the old one still verifies, then revoke after the last outstanding intent expires.

**"What about the admin token leaking?"**
They can flip modes (it's logged + audited + visible in metrics — alert on `PUT /v1/state`). They cannot mint intents or extract beneficiary data. Keep it in a vault, ≥32 chars.

**"Is the demo/console a backdoor?"**
`/console` serves a public HTML shell but every data call inside still requires a `read`-role key and writes prompt for the admin token. Disable it entirely with `PAYREKHA_CONSOLE=off`.

**"Any supply-chain concerns?"**
Core and rules have **zero runtime dependencies** — `npm run check:deps` enforces it in CI. The gateway adds no DB driver unless you install `@payrekha/store-postgres`. Non-root container, read-only rootfs, `cap_drop: ALL`, `no-new-privileges`.

### F. Ops, scale & production

**"HA story?"**
Single active writer + optional fast-promotion standby, or active-active via shared Postgres (`PAYREKHA_SHARED_PG_URL`). A second writer on a single-writer store fences itself permanently — by design, not a bug.

**"Which database does it need?"**
None for single-node file snapshots. Postgres for `PAYREKHA_STATE_PG_URL` snapshots and required for active-active shared state. MySQL/Redis/DynamoDB are extension seams (`SharedStateBackend`), not shipped.

**"Rate limits?"**
Per-key `intentVerificationsPerMinute` (default 5000) on `/v1/intents`, `mintsPerMinute` (default 60) on mint, bounded in-memory state everywhere (LRU ledgers, ring buffers, dedupe capacity) — resource exhaustion degrades visibly, not silently.

**"How do we test it before touching prod?"**
Replay on history → `npm run init` shadow stack → `verify:deploy` (12 checks incl. live canary trip → HIGH_ALERT → audited reset) → a week of shadow → per-kind enforce. Drills exist for crash recovery (`drill:crash`) and active-active (`drill:shared-state`); D1–D10 in [drills.md](drills.md).

**"How do we roll back?"**
Shadow: route traffic directly, done. Enforce: `PUT /v1/state` back to `advise`/`shadow` (audited). Versioned upgrades/rollback and DR are in [upgrades.md](upgrades.md) — rollback = redeploy previous image, state file stays readable.

**"What breaks in an upgrade?"**
Snapshot format is versioned; `docs/upgrades.md` covers the rehearsal (D10 drill) and `state-to-shared.mjs` covers the single→active-active cutover (idempotent, dry-run first).

**"Does it scale horizontally?"**
Yes via active-active shared state, with the honest caveat that heuristic state (velocity/cooling/fingerprint) stays per-replica in Phase 1 — they're REVIEW gates, not authorization counters; LB affinity by `sourceKeyId` keeps them coherent.

**"Multi-tenant / multi-entity?"**
Role-scoped keys + per-key `merchantScope` pinning give per-entity isolation of the settlement surface. There is no tenant object model — segregation is by key id, issuer id and routing.

**"TLS?"**
Terminate at the edge as usual; the listener can additionally do TLS 1.2/1.3 with optional client-cert auth (`PAYREKHA_TLS_*`) as defense-in-depth inside the zone.

### G. The honest limitations — ask these before you adopt

**"What's the catch?"**
Alpha software (`0.1.0-alpha.2`) with illustrative thresholds until tuned on your data. No ML, no hosted service, no dashboard product beyond the built-in console. It is one control layer — not patching, EDR, IAM, or CERT-In reporting.

**"What can it never see?"**
Payouts that bypass the checked path; compromised hosts under it (keys are files unless KMS); a proxy's own failure mode; upstream credential theft itself (it makes the theft unprofitable, it doesn't prevent it).

**"What are the known sharp edges?"**
(1) Mint tier means the gateway holds signing power — graduate to external signing for enforce at scale. (2) Up to one state interval lost on kill -9. (3) Heuristics are per-replica in Phase 1. (4) `enforce` before replaying real traffic turns false positives into declined payouts — shadow first, always.

**"Why should we trust it?"**
Don't — verify: the engine is ~readable TypeScript, the threat model is published ([threat-model.md](threat-model.md)), the rules each have a doc page (`docs/rules/`), the OpenAPI contract is CI-checked, the demo reproduces the advisory's attack chain, and 108 tests run green. The strongest available evidence is your own replay report.

## 14. The shortest honest summary for your design doc

> PayRekha adds a second key to payout authorization: money only moves when the system of record's signed intent is presented alongside the payout credential. It runs in our VPC, stores no raw beneficiary data, defaults to a mode that cannot block traffic, fails closed where failure touches authorization, and produces the decision log an auditor will ask for. Integration is one HTTPS call at the edge plus a signing call from the system of record — pilot via the managed mint endpoint, production via our own Ed25519/KMS signing. Adoption is staged: replay → shadow → advise → enforce-per-kind, and every stage is reversible.

**Where to go next:** [getting-started.md](getting-started.md) (the four stages) · [api/openapi.yaml](api/openapi.yaml) (wire contract) · [intents.md](intents.md) (the signing model) · [adoption.md](adoption.md) (the tier ladder) · [operations.md](operations.md) (runtime) · [production-checklist.md](production-checklist.md) (go-live gate) · [failure-modes.md](failure-modes.md) (what breaks how) · [compatibility.md](compatibility.md) (your stack, specifically) · [trials.md](trials.md) (30-minute verdict)

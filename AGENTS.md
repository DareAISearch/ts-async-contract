# ts-async-contract

TypeScript library holding the **async job contract** shared by DareAISearch services: a caller submits work with an
`Idempotency-Key`, the callee answers `202` with `Job-Id` + `Location`, and later delivers the outcome to the caller's
webhook with `Idempotency-Key`, `Job-Id`, `Webhook-Id`, `Webhook-Timestamp` headers. It gives both sides the header
names, key validation, a canonical (RFC 8785) body hash for replay-vs-conflict detection, the webhook retry rule, and
two Fastify preHandlers. No storage, no HTTP client, no retry loop, no signing. Python twin: `py-async-contract`.

## Stack

Node `>=24` (`.nvmrc`; `preinstall` engine check), ESM, TypeScript `^7.0.2`. **No runtime dependencies**; optional peer
`fastify ^5` (only for the `/fastify` subpath). vitest `^5.0.2`, Prettier `^3.9.9` (`.prettierignore` excludes the shared
fixture). `prepare` builds `dist/` on install from git.

## Public API

Main entry `ts-async-contract` (`src/index.ts`):

| Export | Signature | Purpose |
|---|---|---|
| `IDEMPOTENCY_KEY_HEADER`, `JOB_ID_HEADER`, `LOCATION_HEADER`, `WEBHOOK_ID_HEADER`, `WEBHOOK_TIMESTAMP_HEADER` | `'Idempotency-Key'`, `'Job-Id'`, `'Location'`, `'Webhook-Id'`, `'Webhook-Timestamp'` | hyphenated on purpose (nginx drops underscores) |
| `getHeader` | `(headers: Headers \| Record<string, string \| string[] \| undefined>, name) => string \| undefined` | case-insensitive; a repeated header with several values reads as absent |
| `isValidIdempotencyKey` | `(value) => value is string` | 1–255 chars of `[A-Za-z0-9._:-]` |
| `canonicalJson` | `(value: unknown) => string` | RFC 8785 JCS; `undefined` handled like `JSON.stringify`; throws `TypeError` on NaN/Infinity, bigint, non-plain objects |
| `bodyHash` | `(body: unknown) => string` | sha256 hex of `canonicalJson`; hash the **parsed** body as received, not the validated model |
| `submitHeaders` | `(idempotencyKey) => {'Idempotency-Key': key}` | caller side; invalid key → `TypeError` (caller bug) |
| `parseAcceptedHeaders` | `(headers) => AcceptedJob {jobId, location \| null}` | caller side, reads the 202; no `Job-Id` → `InvalidAcceptedResponseError` |
| `acceptedHeaders` | `(jobId, location) => {Job-Id, Location}` | callee side, for the 202 (first time or replay) |
| `webhookId` | `(jobId, status) => \`${jobId}:${status}\`` | event id, stable across retries |
| `buildWebhookHeaders` | `({idempotencyKey, jobId, status, bearerToken?, timestamp?}) => Record<string,string>` | callee side, rebuild per attempt; adds `Authorization: Bearer` if given |
| `classifyWebhookResponse` | `(statusCode) => 'delivered' \| 'retry' \| 'permanent'` | 2xx delivered; 5xx/429 retry; anything else permanent (timeouts: treat as retry) |
| `parseWebhookHeaders` | `(headers) => WebhookHeaders {idempotencyKey, jobId, webhookId, timestamp}` | caller side; throws `InvalidWebhookHeadersError` (400) |
| Errors | `ContractError(statusCode, message, code)`, `InvalidIdempotencyKeyError` (400 `invalid_idempotency_key`), `IdempotencyKeyConflictError` (409 `idempotency_key_conflict`), `InvalidWebhookHeadersError` (400 `invalid_webhook_headers`), `InvalidAcceptedResponseError` (plain `Error`) | |
| Types | `HeaderSource`, `AcceptedJob`, `BuildWebhookHeadersInput`, `DeliveryOutcome`, `WebhookHeaders` | |

Subpath `ts-async-contract/fastify` (`src/fastify/hooks.ts`, not re-exported from the main entry):

| Export | Purpose |
|---|---|
| `requireIdempotencyKey(request, reply)` | callee submit-route preHandler; sets `request.idempotencyKey` or replies 400 |
| `requireWebhookHeaders(request, reply)` | caller webhook-route preHandler; sets `request.webhookHeaders` or replies 400 |
| `sendContractError(reply, err)` | render a `ContractError` as `{error, message}` (use it for your own 409) |

The hooks **reply directly instead of throwing** because ts-auth-boilerplate's error handler turns unknown errors
into 500.

## Environment variables

None.

## Install, pin, release

- Consumers: `"ts-async-contract": "github:DareAISearch/ts-async-contract#v0.1.0"`.
- Release (inferred, no script): bump `package.json` version, run checks, commit, tag `vX.Y.Z`, push the tag, update
  consumers. Keep `py-async-contract` in step: any change to hashing or headers must land in both.
- Tags: `v0.1.0` only. HEAD is 2 commits past it (README wording and a renamed vector in the shared fixture; no
  `src/` change).

## Consumers (all pin `#v0.1.0`)

`services/platform/web-data-engine`, `services/search-score/search-score-api`, `services/platform/messaging-service`.
Both the main entry and `/fastify` are imported.

## Repo map

```
src/index.ts          # main exports
src/headers.ts        # header constants + getHeader
src/idempotency.ts    # key regex, canonicalJson, bodyHash
src/submit.ts         # caller/callee submit helpers
src/webhook.ts        # webhook headers, id, retry classifier, parser
src/errors.ts         # ContractError family
src/fastify/hooks.ts  # preHandlers (subpath export)
test/**               # vitest; test/fixtures/body_hash_vectors.json is generated by py-async-contract
examples/fastify-server/server.ts
```

## Run & check

```bash
npm install && npm run build
npm test
npm run typecheck && npm run typecheck:test
npm run format:check
```

## TS / Py parity differences

- FastAPI side raises exceptions and needs `register_contract_error_handler(app)`; Fastify hooks reply directly.
- `getHeader` treats a repeated multi-value header as absent; Py `get_header` returns the first value.
- Integer handling: Py formats ints above 2^53 as floats (ECMAScript form) to match JS; TS has no ints beyond
  `number` and rejects `bigint`.
- Invalid key in `submitHeaders`: `TypeError` here, `ValueError` in Py. Field names camelCase vs snake_case.
- The body-hash fixture is generated **only** by `py-async-contract/scripts/generate_body_hash_vectors.py` and copied
  here byte-for-byte; never edit or reformat it.

## Gotchas

- `Webhook-Timestamp` is informational (deliveries are not signed); do not reject on it.
- Receivers must answer a duplicate with 2xx and use 5xx/429 (never 404) to ask for a retry.
- Callees still need a unique index on `(caller, idempotency_key)`; callers must remember processed `Webhook-Id`s.
- Not every service passes keys this way: some use a body `idempotency_key` or `dedupe_key` (kb gaps #31).

## Related docs

`D:\dais\services\docs\dareaisearch-kb\services\platform-core.md`, `flows\*.md`, `gaps-and-risks.md` (#31);
sibling `D:\dais\services\libs\py-async-contract`; `README.md` here (full contract tables).

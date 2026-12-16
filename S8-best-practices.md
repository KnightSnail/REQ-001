---
id: bp-req001-credential-expiry-interception
title: "Guarded business flows: expiry interception, fail-closed contracts and release proof"
version: 1.0.0
status: publish-ready
source_requirement: REQ-001
evidence_stages: [S3, S4, S5, S6, S7]
tags:
  - backend
  - security
  - spring-boot
  - jpa
  - knowledge-graph
  - release-engineering
install:
  kind: markdown-bundle
  entrypoint: S8-best-practices.md
  prerequisites: []
  note: "Self-contained. Copy into the resource center as one item; no code dependency to resolve."
---

# Best Practices — Guarded Business Flows (REQ-001)

Reusable practices distilled from a delivery that added a deterministic credential-expiry guard to money-moving write paths, shipped it through a multi-repo release, and hit a production-only persistence defect. Each entry is **Scenario → Practice → Evidence/confidence → Anti-pattern**. These are intentionally written for reuse on the next guarded-flow/entitlement/limit feature, not as a changelog.

**Confidence legend:** `High` = proven in production or by a real-parser/real-DB test; `Medium` = proven by stage artifacts but not live in every variant; `Low` = reasoned but not independently reproduced.

---

## BP-01 — Production smoke must exercise the real audit/idempotency persistence path

**Scenario.** A new rejection path returns the right HTTP code in unit tests, but production returns 5xx because the audit row violates a database constraint the mocks never enforce.

**Practice.**
- Treat the command-audit / idempotency table as part of the feature contract, not an implementation detail. Enumerate its `NOT NULL`, unique and length constraints before coding the error path.
- Add a **constraint-aware test** that drives the real finalize/persist method (not a re-implementation of the branch) and asserts the persisted object still carries a non-null key/status.
- Add a **live 4xx assertion** in the release smoke: call the blocked flow with and without a client idempotency header, assert the intended 4xx (not 5xx), then query the audit row and assert the key is non-null and within column length.
- Run the blocked flow twice with/without the header; verify business-row counts are unchanged in both cases.

**Evidence / confidence — High.** A blocked deposit passed unit tests yet returned HTTP 500 in production because a nullable-looking Java field mapped to a `NOT NULL` unique column; the fix was proven only after a live smoke with a DB row check (`S7-deploy-ops-record.md` §5; `clarifications.md` D20; `S6-regression-report.md` §0A). The unit test that re-implemented the old branch kept passing and hid the defect.

**Anti-pattern.** Testing the error path against a mock repository and declaring it done; asserting only the exception type/status in a unit test while never round-tripping the audit row through the real schema.

---

## BP-02 — Verify graph reuse for contamination, and treat entity source as authoritative over stale DDL

**Scenario.** Reusing a baseline knowledge-graph snapshot for impact analysis. The snapshot may contain prior-attempt classes, and its `Table.columns` may lag Liquibase `ALTER`s.

**Practice.**
- Before trusting a reused AOS snapshot, run contamination probes for the feature's distinctive symbol stems across `Class`, `Interface`, `Table`, `Package`; a non-zero count for feature-specific names means rebuild/reuse is unsafe.
- Cross-check coverage per target subdomain with real counts and record the snapshot ID + timestamp.
- When the graph's `Table.columns` disagrees with the entity, **trust the JPA entity + the Liquibase change set**; do not “patch” the graph by hand. Record the gap as an open item and cite the entity/change-set lines.
- Keep the parent snapshot ID immutable for downstream incremental imports; do not rebuild the baseline mid-pipeline.

**Evidence / confidence — High.** The baseline snapshot contained no feature classes (probe counts = 0), but `Table m_client_identifier` lacked `issuance_date`/`expiry_date` while the entity mapped them and Liquibase `0248` added them (`S2-graph-overview.md` §4/§6). S3/S4 design used the entity + changeset, not the stale table object.

**Anti-pattern.** Trusting `Table.columns` because it came from the graph; “fixing” the ontology by editing data instead of recording the parser gap; reusing a snapshot that already contains half-built feature classes.

---

## BP-03 — Configuration switches: typed properties, fail-fast validation, true NoOp disabled path

**Scenario.** A security-sensitive interception feature needs an on/off switch per environment, and the off state must not change latency or data access.

**Practice.**
- Bind the switch to a Spring `@ConfigurationProperties` class with `@Validated` and explicit constraints (`@Min`, typed lists). Invalid values must fail startup naming the property and value.
- Default to the intended production state explicitly in code and in the deploy manifest; do not rely on an absent key.
- The disabled implementation must be a **true zero-lookup NoOp** (no repository call, no business-date read), selected by bean wiring, not by an `if` buried in the hot path.
- Never seed `c_configuration` or Liquibase rows for a property that a config property can express.
- Test the off path by asserting the repository is never touched (mock/stub verification), not merely that the method returns.

**Evidence / confidence — High.** `CredentialExpiryProperties` validates `graceDays >= 0` and document-type ids; `NoOpCredentialExpiryGuard` performs no lookup; the live toggle off→200 / on→403 was exercised (`S4-design.md` §2.6; `S7-deploy-ops-record.md` §3–5; `S5-redline-check.md` §6).

**Anti-pattern.** A boolean checked inside every request while still loading an entity/repository; storing security switches in the tenant DB and editing them at runtime without an audit trail; “off” that silently calls the same code and ignores the result.

---

## BP-04 — A dedicated exception + mapper is mandatory when the shared mapper hard-codes its top-level code

**Scenario.** You need a stable machine-readable top-level error code (e.g. for a channel to branch on), but the shared domain-rule mapper nests or replaces the code.

**Practice.**
- Create a dedicated exception type carrying only a generic code/message (no PII, no document identifiers) and a dedicated exception mapper.
- Build the response with the framework's top-level error factory; assert the **top-level** globalisation code and HTTP status, not only the nested `errors[]` array.
- Leave the legacy shared mapper untouched; verify it is not selected for the new exception.
- Assert the body carries no document data, identifiers, dates or stack trace.

**Evidence / confidence — High.** The shared domain-rule mapper hard-codes its top-level code; a dedicated mapper was required to emit top-level `error.msg.client.credential.expired` on HTTP 403, verified in unit and gateway tests and live (`S4-design.md` §2.7; `S5-redline-check.md` §6; `S6-regression-report.md` §4; `S7-deploy-ops-record.md` §5).

**Anti-pattern.** Throwing a generic validation exception and relying on the nested errors array; asserting only `httpStatusCode` while the client branches on `userMessageGlobalisationCode`; leaking document number/issuer/expiry in the message.

---

## BP-05 — Prove JPQL/JPA query parseability with a real parser, and ban reserved-word aliases

**Scenario.** A new repository finder looks fine in a string test but fails at application startup because the JPQL alias is a reserved word or the query is malformed.

**Practice.**
- Prohibit reserved-word aliases (e.g. use `identifierId`, not `id`); make this an explicit review rule.
- Add a test that reads the **real** `@Query` string reflectively from the repository and parses it with the production parser (e.g. EclipseLink `JPQLExpression` + `DefaultEclipseLinkJPQLGrammar`), asserting a `SelectStatement` and no unknown-ending statement.
- Prefer a closed interface projection selecting only the columns needed; never expose sensitive columns through the projection.
- Keep the query test DB-free and run it in the module that owns the repository, so startup regressions are caught before deploy.

**Evidence / confidence — High.** A prior round failed on a reserved-word alias; the final test parses the reflected `@Query` with EclipseLink and asserts `SelectStatement` + no unknown ending (`clarifications.md` D17; `S6-regression-report.md` §4; `S5-redline-check.md` §6 #3). Live startup was clean (`S7-release-note.md` §7).

**Anti-pattern.** Asserting `query.contains("...")` in a string test and calling it covered; using `id`/`order`/`group`/`key` as an alias; testing the query against an H2 dialect when production uses a different parser/dialect.

---

## BP-06 — A channel gateway must not remap a deliberate 403 into 400/502

**Scenario.** The backend returns a deliberate, stable 403 with a specific error code; the customer gateway's generic error handling turns non-2xx into its own 400/502 envelope.

**Practice.**
- Define a predicate on the **stable top-level code**, not on status alone, and pass the downstream body through verbatim for that code only.
- Keep every other mapping unchanged (generic 4xx→400, 5xx→502, ownership→403). Add a test that the exact body (status + top-level code + user message) survives the gateway.
- Do not “improve” the message at the gateway; clients branch on the code.
- Cover the transfer/channel path specifically, because it often has its own retry/compensation wrapper.

**Evidence / confidence — High.** Gateway now passes the 403 body through for the credential-expired code while other mappings are unchanged; verified by `CredentialExpiryGatewayTest` / `TransferControllerTest` and live gateway transfer 403 pass-through (`S4-design.md` §2.9; `S5-redline-check.md` §6 #4; `S7-deploy-ops-record.md` §5).

**Anti-pattern.** `if (!response.is2xx()) throw new BadGatewayException()`; mapping all 4xx to 400; rewriting the body into a gateway-specific schema; swallowing the code into a log line.

---

## BP-07 — Bypass control needs an explicit origin carrier with `finally`-clear, plus reverse caller enumeration

**Scenario.** A guard must block customer-initiated flows but must not break system/batch/import/listener paths that legitimately operate on the same accounts.

**Practice.**
- Use an explicit, narrow origin carrier (thread-local or request-scoped context) with `CUSTOMER` as the default and `EXEMPT` set only at enumerated system entry points; clear it in `finally` so pooled threads cannot leak exemption.
- Never decide exemption by endpoint name, thread name, tenant, or “is internal” heuristics.
- Reverse-enumerate **every** caller of the guarded method (graph `calledBy` + a targeted text search for reflection/command-bus/import handlers) and classify each as blocked or exempt; record the list.
- Add tests for: customer blocked, system exempt, null/unknown client fail-open, and exemption cleared after the call.

**Evidence / confidence — Medium-High.** The design uses `CommandOriginContext` with `finally` clear and an explicit exempt list (`batch`, bulk import handlers, listener, GLIM repayment); graph `calledBy` on the guard enumerates the production callers plus tests (`S4-design.md` §2.5; `S5-redline-check.md` §6; sampling in `S8-knowledge-reflow.md` §4.2). Live verification covered core customer flows; group/GL and FD-funding lacked fixtures (documented limitation), so confidence is not absolute for every exempt variant.

**Anti-pattern.** Exempting by URL prefix or package name; setting a flag without a `finally` clear; assuming “no caller found” means “no impact”; forgetting asynchronous/listener paths that reuse pooled threads.

---

## BP-08 — Rebuild every image that carries changed code, wire config explicitly, and arm rollback

**Scenario.** A multi-repo change touches both the core service and a channel gateway; only the core image is rebuilt, or new properties are absent on the host.

**Practice.**
- Build and deploy **every** image whose source changed (core **and** gateway). Do not assume the gateway is “pass-through only”.
- Wire every new config key explicitly in the environment/compose manifest (e.g. `SPRING_APPLICATION_JSON`), and remove stale/inert keys. Run a config validation (`docker compose config --quiet`) before recreating.
- Before the change, back up the previous image tag + env/compose files; keep an explicit rollback tag.
- Smoke in this order: health/actuator → one allowed flow → all blocked flows (with and without idempotency header) → feature-off path → gateway path. On the **first** failing smoke case, auto-rollback and stop; do not continue a partially failing matrix.
- Record image IDs/digests, rollback tag and whether rollback was used.

**Evidence / confidence — High.** r8 rebuilt both the fineract WAR and gateway jar, recreated both containers, wired `abnk.credential-expiry.*` via `SPRING_APPLICATION_JSON`, removed stale keys, kept rollback armed and unused after a clean matrix (`S7-release-note.md` §4/§6; `S7-deploy-ops-record.md` §2–5).

**Anti-pattern.** Reusing an old gateway image because “the change is in core”; relying on an unset property default; deploying without a rollback tag; continuing the smoke matrix after the first failure and losing the clean rollback point.

---

## Quick reuse checklist

- [ ] Audit-table constraints enumerated (`NOT NULL`, unique, length) before writing the error path.
- [ ] Constraint-aware unit test drives the real persist method; live smoke asserts 4xx + non-null audit key.
- [ ] Reused graph snapshot probed for feature-name contamination; entity + Liquibase are authoritative over stale `Table.columns`.
- [ ] Typed, validated config properties; disabled path is a proven zero-lookup NoOp; no DB seeding.
- [ ] Dedicated exception + mapper; test asserts the **top-level** code and generic body.
- [ ] Real-parser JPQL test; no reserved-word aliases; closed projection.
- [ ] Gateway passes the specific stable 403 body through; all other mappings unchanged.
- [ ] Origin carrier with `finally` clear; every caller of the guard classified blocked/exempt; tests for exempt/fail-open.
- [ ] Both changed images rebuilt; config keys wired explicitly; rollback armed; stop-and-rollback on first smoke failure.

## Publication / install

This file is self-contained: the eight entries above can be copied into the resource center as one item (`bp-req001-credential-expiry-interception`) with no code dependency. For a one-click demo, install the item and open the “Quick reuse checklist”; no environment prerequisites are required.

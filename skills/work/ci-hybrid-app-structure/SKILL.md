---
name: ci-hybrid-app-structure
description: Plan, review or integrate the hybrid structure of an app that runs standalone and, when configured, connects to Collective Intelligence (CI) through the external-apps SDK. Use when starting such an app, checking an existing one against that structure, or adding CI integration to a standalone app.
---

# CI Hybrid App Structure

A **hybrid app** owns its database, UI and sign-in and runs standalone. With CI
configuration present, it also signs users in through CI and exposes its actions
to CI agents as gateway tools. This skill owns only the hybrid contract below.
Placement rules stay with their owners:

- backend layers: `$backend-domain-structure`, plus the stack skill in use
  (for example `$effect-backend-structure` or `$nestjs-best-practices`);
- frontend layers, pages and authentication: `$frontend-domain-structure` and
  `$web-frontend-architect`;
- finding severity and new heuristics: `$cto-heuristics`.

The contract fixes boundaries, not a stack. Name the stack the repository already
uses; examples in a plan follow that stack.

Every mode starts read-only: apply `$readonly` for inspection, checks and
proposals. Only `integrate` writes code, and only after the user confirms its
plan; that confirmation authorizes exactly the changes in the confirmed plan.

## Hybrid contract

### Repository

- `apps/backend` and `apps/frontend`. A shared package earns its place only with a
  second real consumer; the frontend generates its API client from the backend
  OpenAPI document.
- One backend entrypoint with process roles (`all | api | worker | migrate`).
  Background work runs in `worker`: SDK gateway operations execute synchronously.

### Backend

| Owner | Holds |
| --- | --- |
| `features/<domain>/` | product behavior; CI-neutral |
| `features/tools/` | tool catalog: id, description, input/output schema, effects, idempotency, and the feature action each entry calls |
| `platform/auth/` | sign-in mode chosen by configuration: CI federation or local sign-in; both resolve to one app member model; first admin through a setup route guarded by a configured token |
| `platform/collective-intelligence/` | optional CI module: turns the tool catalog into SDK gateway operations and mounts the gateway routes |
| `integrations/collective-intelligence/` | gateway state: connection grants, replay |
| `database/` | schema, migrations, and every SQL query inside repositories |
| composition root | selects implementations from configuration: sign-in mode, CI on or off, external providers |

### Frontend

Canonical `$frontend-domain-structure` layers. One shell per audience under
`composition/routing/shells/`. The access feature adapts sign-in to the
configured mode; the CI client SDK binding lives in `integrations/`.

### Mode matrix

| Concern | Standalone | CI connected |
| --- | --- | --- |
| Sign-in | local (Better Auth through the SDK adapter or the stack's equivalent) | CI federation |
| Member source | app invitations | CI accounts, mapped to app members |
| Admin role | managed in the app | managed in the app |
| Agent access | none, or app UI only | gateway tools from the catalog |
| Outbound integration | app webhooks | app webhooks plus pull through tools |

### Invariants

Each invariant names its check.

1. Only `platform/auth/`, `platform/collective-intelligence/` and
   `integrations/collective-intelligence/` import the CI server SDK. Check: import
   lint or search.
2. The app boots and passes its suite with no CI configuration. Check: CI-less
   test run.
3. Each gateway operation comes from exactly one catalog entry, and each entry
   calls one feature action; product rules live in the action. Check: catalog
   test.
4. The acting member of a tool call is the caller identity the installed SDK
   version supplies, or an explicit input under a documented policy. Every change
   records its channel ("via CI"). Check: action test per channel.
5. A deployment has one sign-in mode; both modes produce the same member record.
   Check: auth contract test per mode.
6. Long or retried work leaves gateway handlers for the worker. Check:
   declarations use bounded timeouts; jobs are enqueued transactionally.
7. Secrets and refresh tokens are encrypted at rest, including any CI session
   store. Check: schema review.

## Modes

Facts about the CI SDK vary by version. In every mode, first read
[Version checks](references/version-checks.md) against the SDK version in the
lockfile, and record that version.

### plan <app or scope>

Apply `$readonly`. Read the accepted decisions (grill log, spec, architecture).
Fit the backend through its layer skills and the frontend through
`$web-frontend-architect`. Return the tree, the filled mode matrix, one traced
flow per mode (standalone member → action; CI agent tool → action), and the open
decisions. Complete when every contract owner has concrete content in the tree
and every invariant has a planned check.

### review [path]

Apply `$readonly`. Mark each invariant and each contract owner *holds*,
*violated* or *unknown*, with `path:line` evidence. Verify each check by
inspection: imports, tests present, declarations, schema. Run a command only
when it is known to be non-mutating; otherwise mark the verdict *unknown* and
name the run that would settle it. Rank violations on the `$cto-heuristics`
P0–P3 scale; when a violation reveals a principle the catalog lacks, propose it
through `$cto-heuristics extract`. Complete when every invariant carries a
verdict with evidence.

### integrate [path]

For a standalone app gaining CI. Two phases:

1. **Plan**, under `$readonly`. Confirm features are CI-neutral and a tool
   catalog exists; otherwise plan its extraction first. Return the integration
   plan: files to add or move, configuration keys, sign-in mode wiring, gateway
   state, and the check for each invariant. Stop and wait for the user's
   confirmation. A question, a revision request or silence is not confirmation.
2. **Apply**, after explicit confirmation. Make exactly the confirmed changes as
   the smallest coherent change; a material deviation goes back to the user as a
   revised plan. Run the narrowest type, lint and test checks the repository
   supports. Complete when the confirmed changes are in place and invariants
   1–2 hold: the app still boots and passes without CI configuration. Report
   each check actually run and its result.

---
name: ci-hybrid-app-structure
description: Plan, review or integrate the hybrid structure of a CI solution turborepo app that runs standalone and, when configured, connects to Collective Intelligence (CI) through the external-apps SDK. Use when starting such an app, checking an existing one against that structure, or adding CI integration to a standalone app.
---

# CI Hybrid App Structure

A **hybrid app** owns its database, UI and sign-in and runs standalone. With CI
configuration present, it also signs users in through CI and exposes its actions
to CI agents as gateway tools. This skill owns only the hybrid contract below.
Placement rules stay with their owners:

- repository, packages, domains and parts: `$ci-solution-structure`;
- backend layers: `$backend-domain-structure`, plus the stack skill in use
  (for example `$effect-backend-structure` or `$nestjs-best-practices`), inside
  each `server` part and the backend app;
- frontend layers, pages and authentication: `$frontend-domain-structure` and
  `$web-frontend-architect`, inside each `client` part and the frontend app;
- frontend flow behavior (state machines with replaceable actors) and, on an
  explicit mock request, simulated sources: `$mock-philosophy`;
- finding severity and new heuristics: `$cto-heuristics`.

The contract fixes boundaries, not a stack. Name the stack the repository already
uses; examples in a plan follow that stack.

Every mode starts read-only: apply `$readonly` for inspection, checks and
proposals. Only `integrate` writes code, and only after the user confirms its
plan; that confirmation authorizes exactly the changes in the confirmed plan.

## Hybrid contract

### Repository

- One CI solution turborepo, placed by `$ci-solution-structure`: product code in
  domain parts under `packages/features/<domain>/` or
  `packages/products/<product>/<domain>/`, machinery in `packages/modules/`, and
  two composition apps: a backend app (server root) and a frontend app (routes
  and shells). Take their folder and package names from the project's accepted
  decisions; with none, use `apps/backend` and `apps/frontend`. A precedent
  repository's names are not a default.
- The HTTP contract lives in each domain's `model` part; the frontend app calls
  it through the typed client. An OpenAPI document generated from the backend
  app serves external consumers only.
- One backend entrypoint with process roles (`all | api | worker | migrate`).
  Background work runs in `worker`: SDK gateway operations execute synchronously.

### Backend

| Place | Holds |
| --- | --- |
| domain `model` part | contract, schemas, pure rules; CI-neutral |
| domain `server` part | product behavior (CI-neutral), handlers, and the domain's tables and repositories with every SQL query |
| tools feature domain | tool catalog in its `server` part: id, description, input/output schema, effects, idempotency, and the feature action each entry calls through that domain's `model` |
| members feature domain | the one app member model both sign-in modes resolve to |
| `packages/modules/` auth package | sign-in mode chosen by configuration: CI federation or local sign-in; first admin through a setup route guarded by a configured token |
| `packages/modules/` CI gateway package | optional CI module: turns the tool catalog into SDK gateway operations; gateway state (connection grants, replay) |
| `packages/modules/` database package | connection and migration runner, no business terms |
| backend app | composition root: process roles, mounts the gateway when CI is on, selects sign-in mode and external providers from configuration, holds the migrations |

### Frontend

Canonical `$frontend-domain-structure` layers in the frontend app and in each
domain `client` part. One shell per audience under the app's
`composition/routing/shells/`. The access feature adapts sign-in to the
configured mode; the CI client SDK binding lives in the frontend app's
`integrations/`.

Screens use `@collective-intelligence/ui-react` by default, re-exported by the
solution's design system package under `packages/ui/` (placed by
`$ci-solution-structure`); a library named in the project's accepted decisions
replaces it. `client` parts and the frontend app import components only from
that package, and a missing piece is added there. This settles the
design-system input `$web-frontend-architect` asks for; the composition
standard still comes from the project.

Each multi-step or asynchronous flow of a `client` part (a submission that
re-checks data, a connect callback, an editor that saves) is an explicit state
machine: apply "Model behavior with state machines" from `$mock-philosophy`, and
its XState and Effect mapping when the stack uses them. Views send events and
render state; actors call the typed client built from the domain `model`
contract. This holds with or without a mock.

**Mock delivery.** When the user explicitly asks for a mock or a simulated
frontend, apply `$mock-philosophy` in full to the frontend. The contract a live
source will serve stays in the domain `model` part; seeds, in-memory
repositories and simulated actors go in the owning `client` part's `simulated/`
subpath, and only the frontend app's composition or tests select them. The mock
builds no backend handlers, migrations, gateway operations or CI connection.
Going live swaps the source and its composition binding while views and
machines stay unchanged. Without that explicit request, actors call the real
backend.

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

1. Only the auth and CI gateway packages under `packages/modules/` and the server
   app's composition import the CI server SDK; no domain part imports it. Check:
   `turbo boundaries`, import lint or search.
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
8. Each multi-step or asynchronous frontend flow is a state machine with
   replaceable actors; under a mock, only the frontend app's composition or
   tests import `simulated/` sources. Check: a machine test per flow; import
   search for `simulated/`.
9. UI components come from the design system package (default
   `@collective-intelligence/ui-react`). Check: import search for the UI
   library outside `packages/ui/`.

## Modes

Facts about the CI SDK vary by version. In every mode, first read
[Version checks](references/version-checks.md) against the SDK version in the
lockfile, and record that version.

### plan <app or scope>

Apply `$readonly`. Read the accepted decisions (grill log, spec, architecture).
Place packages and parts through `$ci-solution-structure`, fit each `server`
part and the backend app through their layer skills, the frontend through
`$web-frontend-architect`, and each frontend flow as a state machine through
`$mock-philosophy`; under an explicit mock request, plan the simulated sources
and their composition binding in place of backend work. Return the tree, the
filled mode matrix, the list of frontend flows with their machines, one traced
flow per mode (standalone member → action; CI agent tool → action), and the open
decisions. Complete when every contract owner has concrete content in the tree
and every invariant has a planned check.

### review [path]

Apply `$readonly`. Mark each invariant and each contract owner *holds*,
*violated* or *unknown*, with `path:line` evidence. Verify each check by
inspection: imports, tests present, declarations, schema; run `turbo boundaries`
and the Layout Guard when they are non-mutating. Run a command only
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

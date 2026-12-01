# Version checks

Answer each question from the installed CI server SDK (README, package exports,
type declarations) and record the answer with the version. These facts changed
across releases; a cached answer from another project is a lead, not evidence.

1. Gateway caller identity: does the handler context expose the triggering CI
   user (mapped user id, delegated subject), or only the connection principal?
   Drives invariant 4.
2. Operation declaration: effects, idempotency, retry and execution fields; is
   execution still synchronous-only, and what timeout ceiling applies?
3. Local sign-in adapter: which options the wrapper strips (plugins, server API,
   hooks) and how invite-only sign-up can be enforced.
4. Federated sign-in session store: which session kinds exist and whether the
   database store encrypts refresh tokens. Drives invariant 7.
5. Persistence helpers: platform tables, replay and grant stores, ORM peer range,
   and whether migrations stay explicit.
6. Runtime adapters available for the repository's stack (Effect, NestJS,
   Express, Next.js, web).
7. Helpers for email, jobs, scheduling or outbound webhooks; expected none, so
   the app owns them.

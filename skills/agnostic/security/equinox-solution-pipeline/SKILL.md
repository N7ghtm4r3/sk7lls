---
name: equinox-solution-pipeline
description: Design, implement, or review the Equinox Compose Multiplatform application release pipeline on GitHub Actions, using the established Axion, Gradle Play Publisher, Apple Actions, JReleaser, and Vercel flow for Android, iOS, desktop, and web. Use also for read-only context ingestion to understand its flow and compare relevant pipelines in other repositories.
---

# Equinox Solution Pipeline

Use the application release contract established in LSync as this skill's profile. Re-read the target repository's workflows, Gradle configuration, release guide, and publisher configuration before changing them. Preserve installed versions and resolve actual module paths, schemes, package names, and artifact locations from the repository.

## Reference and specialization

Read [agv-architect-pipeline](../agv-architect-pipeline/SKILL.md) as the base reference. Apply its discovery, native ownership, version analysis, simplification, validation, and security review, including its referenced skills. Keep those shared instructions there rather than duplicating them here.

This application profile specializes the base in these areas:

- Publish application packages through the target owners below. Vanniktech applies only to an actual Maven publication already in scope.
- Treat the GitHub release as the desktop destination, parallel with the other publishers. It is not the final gate after every destination; the workflow run records overall success.
- Allow the directly required publisher configuration, including JReleaser and Vercel files and minimal native Gradle plugin/signing configuration. Preserve the base boundary against executable helpers, custom Gradle tasks, production/test changes, and unrelated toolchain upgrades.
- Allow repository-local YAML composite actions for genuinely shared steps that compose existing native commands and actions. This extends the base's workflow-only glue boundary and local-action restriction; its limits on custom release logic and executable helper scripts still apply. Include composite action contents in simplification, static validation, and the final security review.

Read [references/vercel.md](references/vercel.md) when designing, implementing, or explaining the Web publisher or its activation.

## Ingest pipeline context before design

When this skill is invoked, complete the base discovery and this read-only comparison before proposing changes. Establish from the request whether the user wants context collection, design, implementation, or review. Reuse evidence already inspected in the conversation when its revision and applicability remain relevant.

First map the target repository's actual flow: triggers, job dependencies, build/test order, runner boundaries, artifact producers and consumers, publication gates, and failure or recovery behavior. Read existing run results and logs where available; record uncertainties instead of executing repository code during discovery.

Then inspect a bounded, relevant selection of pipelines in **other repositories**. Select examples by the platform, tooling, workflow responsibility, or failure boundary under investigation; a complete Compose Multiplatform match is not required. Prefer maintained projects and official examples. Read the actual workflows and referenced actions or scripts needed to understand their behavior, supplemented by primary documentation and relevant upstream issues. Search snippets and matching action names alone are insufficient evidence.

Compare the dimensions that matter to the current question:

- stage order, build/test separation, artifact transfers, gates, and publication ownership;
- runner OS, architecture, CPU, memory, disk, virtualization, and hosted-runner tier;
- pinned action/tool versions and dynamically downloaded dependencies that those pins do not fix;
- caches, parallelism, timeouts, retries, cancellation, diagnostics, and recovery.

Check whether the external jobs are enabled and whether their conditions allow execution. Where accessible, inspect recent run results and logs for the cited revision. Configuration does not prove successful execution; a green run does not prove a retry or fallback was exercised. Mark unavailable execution evidence and resource details as unknown.

Return a compact context brief in the conversation: the current flow, a comparison table with source links and inspected revisions or access dates, applicable patterns, material differences, and unresolved questions. Separate observed facts from hypotheses. Similar symptoms or an upstream issue do not establish this repository's root cause. Treat external choices as candidates, and identify the local evidence or validation needed before adopting them.

This phase only collects context: do not edit repositories, install or execute external code, or launch or rerun pipelines. Save a report only when requested. Respect access constraints and state the sample's limits; never claim an exhaustive survey. Stop collecting examples when the relevant patterns and compatibility gaps are clear and further sources repeat them.

Done when the flow and comparison are grounded in cited evidence and unknowns are explicit. For context-only requests, finish with the brief. Otherwise continue the requested design, implementation, or review using this context within the existing authorization boundary; a read-only request remains read-only.

## Established release flow

Preserve these choices when working on this pipeline. For another repository, reconcile them with its existing release contract instead of silently overwriting that contract.

| Trigger | Channel | Android | iOS | Desktop | Web |
| --- | --- | --- | --- | --- | --- |
| Push to `develop` | Axion RC | Play internal | TestFlight upload and processing | GitHub prerelease | Vercel Preview |
| Push to `main` | Axion stable | Play production | App Store Connect upload and processing | GitHub release | Vercel Production |

Keep PR CI separate, read-only, and without release secrets. Establish entrypoints from distinct release intents, triggers, destinations, and operating constraints before extracting shared implementation. In this profile, `release-staging.yml` handles pushes to `develop` and `release-prod.yml` handles pushes to `main` as separate entry workflows. Preserve the agreed names and make each run show the selected channel's graph. A single entrypoint fits a single release intent or an explicit user choice; shared implementation, counters, and queues alone do not justify merging distinct flows.

The release graph is: prepare identity, then required tests, then all required packages, then native JReleaser dry run, then publish the Axion tag, then independent target publishers in parallel. In the established job structure every publisher uses `needs: [prepare, tag]`; the tag job carries the full test/package/preflight barrier. Do not make Web depend on iOS or serialize independent publishers.

Both channels require passing tests. Use the existing native and Parikshan tasks and target/class matrices; retain genuine product failures. Matrix fail-fast and release cancellation must not interrupt sibling work that may already have published.

## Reuse within flow boundaries

Compare the flows' actual behavior, inputs, outputs, credential scope, and failure semantics. Extract the parts with the same contract, keeping channel-specific policy visible in the owning workflow. Choose the smallest useful reuse boundary:

- **Inline steps:** short or single-use operations where extraction adds more indirection than value.
- **Composite actions:** repeated step sequences that run within the caller's job and compose supported commands or actions. They share that job's runner and permissions; they do not create an execution or permission boundary.
- **Reusable workflows:** shared jobs or a genuinely common job graph, including runner selection, dependencies, environments, and gates. Distinct entry workflows may call the same reusable workflow with explicit channel inputs.

Keep triggers and channel selection in the entry workflows, and orchestration and credential boundaries in workflow jobs. A composite action receives only the inputs and credentials its steps need. Extracting common work must preserve visible dependencies, release gates, and failure behavior; avoid adding wrappers whose only purpose is forwarding a call. See GitHub's [reuse comparison](https://docs.github.com/en/actions/concepts/workflows-and-actions/reusing-workflow-configurations) when choosing between composite actions and reusable workflows.

In this application profile, group each platform's tests in a dedicated reusable workflow whenever they expand into multiple jobs, including matrix entries. Expose one caller job named for the platform; the called workflow owns its runners, matrices, test commands, and reports. Preserve parallelism, artifact contracts, inputs, permissions, and required or non-blocking failure semantics. A platform with a single test job may remain inline.

## Native target owners

| Target | Build/package owner | Publication owner and terminal state |
| --- | --- | --- |
| Android | Android Gradle plugin, signed release AAB | Gradle Play Publisher consumes the stored AAB with its native artifact-directory option; configured internal/production track, duplicate/conflict errors preserved. |
| iOS | Native Xcode archive/export and Apple signing/provisioning actions | `Apple-Actions/upload-testflight-build` consumes the stored IPA and waits for processing. Upload/processing does not submit App Store review or make the app publicly available. |
| Desktop | Compose Gradle packaging tasks on the required OS runners | JReleaser publishes DEB, MSI, and DMG assets and generated notes to GitHub. Signing/notarization needs its own established contract. |
| Web | Kotlin/Gradle browser distribution task | Vercel CLI deploys the stored distribution through the Build Output API; see the Web reference. |

Use native task/action/CLI APIs at the repository's pinned versions. The established iOS packaging owner is Xcode; do not replace it with an additional Gradle wrapper plugin merely to make every target look alike. The JReleaser dry run validates its own configuration and artifacts, not every destination's credentials or eventual success.

## Identity, artifacts, and notes

Freeze the source SHA, branch/channel, Axion version and tag, run identity, mobile build number, and changelog baseline before packaging. Preserve detached-checkout branch context and tag ownership checks. A rerun must retain the same identity and bytes.

Axion owns semantic versions and tags. Resolve mobile build numbering separately from workflow layout: where channels share a publication namespace, use a supported source that preserves unique, increasing numbers across those channels and the already published history. GitHub's `run_number` is scoped to a particular workflow, so independent entrypoints cannot treat their counters as one shared sequence. Verify destination limits and retry stability before changing entrypoints or numbering; freeze the allocated number in the release identity.

Keep the established seven-day retention for release identity, distributables, and test reports. Download packages from the same run with native digest verification. Publish the stored packages without rebuilding, renumbering, or restoring signing files/workspaces from artifacts.

Axion prepares the tag locally before tests and pushes it only after the release barrier. Configure JReleaser to use that existing tag rather than creating another. Generate notes with its conventional-commits changelog, including uncategorized commits: RCs compare to the previous RC in the same cycle or the previous stable; stable releases compare to the previous stable. Preserve the frozen baseline and avoid a generated changelog commit.

## Failure and recovery

Keep one non-cancelling release queue for shared version/tag state. A failed RC permits later RCs. An incomplete production run that reached tag publication blocks a later production release until reconciled; a failure before that boundary can be addressed by a new push. This does not make failing staging tests optional.

Share the queue across the relevant entry workflows. Resolve recovery history by channel and release identity using the actual workflow entrypoints; when splitting or renaming workflows, include relevant prior runs so incomplete publications remain discoverable.

Recovery uses **Re-run failed jobs** on the original run while its artifacts exist. Reject missing/expired artifacts, a tag pointing to another commit, or a retry superseded on the same channel. Reconcile an upload accepted by a destination before retrying a job that subsequently failed. Do not implement automatic rollback, duplicate-success heuristics, or a custom resume engine.

## Validate and report

Use the base skill's static checks and final review. For a publisher-only change, compare the parsed workflow graph to confirm unrelated jobs, the release barrier, parallel publishers, and artifact retention remain intact. Verify native command flags without performing a real deployment merely as a check.

For entrypoint or reuse changes, check each trigger selects only its intended flow, shared components preserve inputs, credential scope, outputs, and gates, and both channels retain the required numbering, queue, and recovery behavior. Include cross-channel numbering, retries, and history across the old and new entrypoints when a migration is involved. Confirm every extracted action or workflow removes meaningful repetition or owns a necessary execution boundary.

After any change to test job structure, inspect every platform in both release channel graphs, including unchanged targets. Confirm each platform with multiple test jobs is grouped under its named caller job. Trace dependencies to verify that packaging and tag publication wait for every required test group, while explicitly non-blocking checks retain their behavior.

Report the changed target, checks actually performed, remaining activation configuration, and which destination states were not exercised. Keep implementation separate from external activation; creating accounts/projects, granting access, configuring secrets/domains, or publishing remotely requires authorization for that action.

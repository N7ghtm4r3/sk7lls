# Using aso

Keep `aso` as the single source of its store checklists, visual criteria, and benchmarks. This file only defines dependency resolution and reading scope. Do not change aso or vendor its instructions into this skill.

## Resolve the source

Resolve `aso` through the host's available skill catalog first. Otherwise inspect the [installed sibling `aso`](../../aso/SKILL.md); in the categorized source checkout, its canonical source is `skills/agnostic/frontend/aso/SKILL.md`. Resolve symlinks and use the discovered root for its `references/` files.

If it is missing, report the dependency and continue from official documentation and the approved direction alone; do not invent its content or claim it was used.

## Scope for app identity

Read only the sections each step needs:

| Step | Reference within aso | Use |
| --- | --- | --- |
| Destination checklist | `references/apple-specs.md`, Screenshot Specs and App Preview Video Specs; `references/google-play-specs.md`, Prohibited in Metadata, Screenshot Specs, Feature Graphic, and Preview Video | List what to verify for each output profile in [Verify destination requirements](brand-captures.md#verify-destination-requirements). |
| Screenshot planning | `references/scoring-criteria.md`, Visual Assets; `references/benchmarks.md`, Screenshot Impact | Suggest the screenshot count, story order, and the capabilities that lead the first three screenshots. |
| Store icon concepts | `references/scoring-criteria.md`, Visual Assets (icon); `references/google-play-specs.md`, App Icon and Prohibited in Metadata | Apply its distinctiveness and prohibited-content criteria to store-bound icon concepts. A monogram or letterform chosen as the glyph is a design construction, not icon text. |
| Screenshot gallery review | `references/scoring-criteria.md`, Visual Assets | Apply its screenshot criteria to the final screenshot gallery. |
| Video review | `references/google-play-specs.md`, Preview Video; `references/apple-specs.md`, App Preview Video Specs; `references/benchmarks.md`, Preview Video Impact | Apply its opening-seconds and silent-playback guidance to each video draft. |

Its findings are suggestions: the user's explicit choices and the approved direction prevail. Its spec files are dated snapshots, so take every value from current official documentation. Its benchmarks and scoring thresholds, including screenshot counts, inform suggestions and review without becoming deliverable requirements; caption word counts follow the length rule in [marketing-copy-usage.md](marketing-copy-usage.md#scope-for-store-stills).

Its listing audit, competitor comparison, keywords, ratings and reviews, report template, and App Store Connect CLI (`asc`) stay outside this skill; they belong to a separate use of aso.

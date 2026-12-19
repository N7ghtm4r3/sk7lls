---
name: lego-design
description: |
  Place app code in the Lego Design structure: bricks, sets and scenes for UI components, plus
  models, repositories, constants, helpers and utils. Use when creating, moving or reviewing a UI
  component or app file, deciding where it belongs, promoting a feature component to shared, or
  checking dependency direction between folders.
---

# Lego Design

Lego Design gives every file one owner. For UI components the owner is chosen by two questions:
does it know the domain models, and how many features use it. Three leading words carry the UI
model:

- **Brick**: a design-system piece. Knows no domain model.
- **Set**: a shared piece built from bricks around one domain. Knows the domain models.
- **Scene**: a feature (screen, pane, dialog) and the pieces only it uses. A **pane** is a
  standalone scene that any other scene can import: it has its own state holder and does not know
  its host.

## Structure

```
app/
├── models/                      domain models only
│   └── <domain>/                optional grouping by domain
├── repositories/                data access for the models
├── constants/                   fixed values shared by two or more features: ids, keys, limits
├── helpers/                     stateful app infrastructure: session, network client, navigation
├── utils/                       pure functions: input → output, no state
└── ui/
    ├── designsystem/            bricks
    │   ├── theme/               colors, typography, shapes, icons/
    │   └── components/          design-system components
    │       └── <kind>/          optional grouping by kind (pickers/, form/)
    ├── components/              sets
    │   └── <domain>/            one folder per domain (users/, orders/)
    ├── screens/                 scenes
    │   └── <feature>/
    │       ├── presenter/       UI entry point (screen, pane, dialog)
    │       ├── presentation/    state holder (ViewModel, store, controller)
    │       ├── components/      pieces used by this feature only
    │       ├── states/          optional: UI state types
    │       └── models/          optional: models used by this feature only
    ├── panes/                   standalone scenes any scene can import, when the app has panes
    │   └── <feature>/           same layout as screens/<feature>/
    └── dialogs/                 scenes, when the app has standalone dialogs
        └── <feature>/           same layout as screens/<feature>/
```

Inside a feature:

- `presenter/` holds the entry point. It is the only place that connects the state holder to the
  components.
- `presentation/` holds the state holder.
- `components/` holds the scene pieces; they receive state and callbacks from the presenter.
- `states/` and `models/` exist only when the feature needs them. A feature with only an entry
  point, such as a simple dialog, has only `presenter/`.

## Placement

Place a non-UI file by what it is:

- A domain model → `models/`. A model holds no UI-library type.
- A model used by a single feature → that feature's `models/`. Promote it to `models/` the moment
  a second feature needs it.
- Code that reads or writes models from a source → `repositories/`.
- A fixed value (id, key, limit) used by two or more features → `constants/`. A value used by a
  single feature stays in that feature; promote it the moment a second feature needs it.
- Code that holds state, performs I/O or depends on the running app → `helpers/`.
- A function whose output depends only on its input → `utils/`.

Place a feature's entry point by its kind: `screens/`, `panes/` or `dialogs/`. A pane stays in
`panes/` however many scenes import it.

Place any other UI component or UI type with these questions, in order. The first match wins.

1. It knows no domain and no feature: it imports no domain model, repository, helper or feature
   type, and holds no feature-specific content → **brick**, however many features use it.
2. It is used by a single feature → **scene** piece.
3. It is used by two or more features → **set**.

Rules that come with each UI layer:

- **Brick**: inputs are text, colors, icons, state values and callbacks. Navigation and actions
  arrive as callbacks. A brick depends only on `theme/`, `utils/`, `constants/` and external UI
  libraries.
- **Set**: built from bricks. A self-contained set may load its own data (list, search, paging).
  State the parent must read or preset (a selection, a chosen value) arrives as a parameter with
  change callbacks, so the parent's state holder stays the single source of truth. A set is a piece
  inside a region (a user picker, an order card) and has no `presentation/`; a whole region with
  its own state holder is a pane.
- **Pane**: a host imports only its entry point from `presenter/`. Input from the host (a selected
  id) arrives as a parameter, and events (a selection, a close) leave through callbacks. The state
  holder stays private to the pane.
- **Scene piece**: promote it to a set the moment a second feature needs it, never before.
- A UI-library adapter type (a wrapper around a third-party widget's model) lives in the set that
  creates it, beside the component, not in `models/`.

## Dependency direction

```
ui/screens, ui/dialogs → ui/panes → ui/components → ui/designsystem
                             ↓            ↓
          repositories, helpers    →    models    ←    utils    ←    constants
```

| Folder | Imports | Never imports |
| --- | --- | --- |
| `models/` | `utils/`, `constants/` | `ui/`, `repositories/`, `helpers/` |
| `constants/` | external libraries only | any project folder |
| `utils/` | `constants/`, external libraries | any other project folder |
| `repositories/` | `models/`, `helpers/`, `utils/`, `constants/` | `ui/` |
| `helpers/` | `models/`, `utils/`, `constants/` | `ui/`, `repositories/` |
| `ui/designsystem/` | `utils/`, `constants/` | `models/`, `repositories/`, `helpers/`, `ui/components/`, features |
| `ui/components/` | `ui/designsystem/`, `models/`, `repositories/`, `helpers/`, `utils/`, `constants/` | features |
| `ui/panes/` | everything above; another pane's `presenter/`, without cycles | screens, dialogs, the rest of another pane |
| `ui/screens/`, `ui/dialogs/` | everything above; from a pane, only its `presenter/` | other screens and dialogs, the rest of a pane |

An import against this table is a reversed dependency. Fix it by moving the shared type down:
into the set that uses it, or into `models/` when it carries no UI concern.

## Workflow

1. List the files in scope: the files the request creates, moves or reviews.
2. For each file, record what it imports from the project and, for a UI component, count the
   features that use it.
3. Place each file with the Placement rules and check every import against the Dependency
   direction table.
4. Complete in the requested mode.
   - **Review**: report each file with its layer, current and target path, and every rule it
     breaks. Change no file.
   - **Implement**: move only what the request asks for, with the VCS move command. Update the
     module or package declaration and every import, add imports for symbols the file reached
     implicitly from its old location, and move every platform variant of the file with it
     (Kotlin `expect`/`actual` source sets, `.ios`/`.android`/`.web` files). Then run the
     project's build or type check for every target it declares.

## Completion

- Review is complete when every file in scope has a layer and a target path, and each broken rule
  cites the import or usage that breaks it.
- Implement is complete when every moved file sits in its folder, no import points at an old
  path, every platform variant sits beside its counterpart, and each declared target builds.

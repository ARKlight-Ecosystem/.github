# ARKlight Ecosystem Documentation

The central documentation index for the ARKlight ecosystem. It **links** to the docs; it
does not move or copy them. Every document stays in the repository that owns it, and this
page is the one place that maps them all.

> **Verified against:** ARKlight-Alpha `main` @ `6b8da4b` and ARKlight `main` @ `068035b`
> (both 2026-12-05); C_ARKlight @ `65b10b2`; ARKlight Component Collections @ `b07e7c0`;
> ARKlight Viewer @ `b1ca542` (all 2026-12-05); IDE-Plugins @ `ab98da2` (2026-12-06).
> ARKlight links point at **ARKlight-Alpha**, where the docs and the language are developed.
> It used to be the `alpha` branch of the ARKlight repo; it is now its own repository, and
> that branch no longer exists, so any old `.../ARKlight/blob/alpha/...` link is dead.
> ARKlight `main` catches up in releases and is older: its docs are a subset (see
> [below](#arklight-docs)).

## Start here

1. [**The Pitch**](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/PITCH.md):
   the problem ARKlight is solving and the larger idea behind it.
2. [**What is ARKlight?**](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/WHAT-ARKLIGHT-IS.md):
   a concise definition of what it is, how it works, and what it provides today.
3. [**Foundational docs**](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs/Foundational):
   architecture, compiler model, and design decisions, indexed below.

## Philosophy

- **"The browser never executes Python."** Output is plain HTML, CSS, and vanilla JS; the
  compiler is the only thing that runs Python
  ([`arklight/__init__.py`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/arklight/__init__.py)).
- **"No eval, no new Function, no string ever executed as code."** The shipped runtime never
  turns a string into executable code, even through a vendored dependency's optional feature
  ([`js/render.py`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/arklight/backend/js/render.py),
  [`html/attrs.py`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/arklight/backend/html/attrs.py)).
- **"Fail loudly at build time, not silently in the browser."** Anything wrong with a site
  should raise a `ValidationError` during `arklight build`, never surface as broken behavior
  after deployment
  ([`ir/validate.py`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/arklight/ir/validate.py),
  [`config.py`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/arklight/config.py)).
- **"Only ship what's used."** The compiler emits the minimum HTML, CSS, and JS a site's IR
  actually needs; nothing is bundled unconditionally
  ([`js/htmx.py`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/arklight/backend/js/htmx.py)).
- **Compiled markup is honest about what it does.** "Inspectable, predictable" output is the
  point of compiling to plain HTML at all.
- **Compiler first, runtime last.** The compiler owns the work; the target runtime gets as
  little as possible. The full agreement, including the four-question rule for judging any
  new feature, is in
  [`SYSTEM-DESIGN-AGREEMENTS.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/SYSTEM-DESIGN-AGREEMENTS.md).

## Documentation by repository

| Repository | Where its docs are |
|---|---|
| [**ARKlight-Alpha**](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha) | [`docs/README.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/README.md), detailed [below](#arklight-docs) |
| [**ARKlight**](https://github.com/ARKlight-Ecosystem/ARKlight) (`main`) | [`docs/README.md`](https://github.com/ARKlight-Ecosystem/ARKlight/blob/main/docs/README.md), a subset of the above that only takes what is judged stable |
| [**C_ARKlight**](https://github.com/ARKlight-Ecosystem/C_ARKlight) | [`docs/`](https://github.com/ARKlight-Ecosystem/C_ARKlight/tree/main/docs), detailed [below](#c_arklight-docs) |
| [**ARKlight Component Collections**](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections) | [`docs/README.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections/blob/main/docs/README.md) |
| [**ARKlight Viewer for Android**](https://github.com/ARKlight-Ecosystem/ARKlight-Viewer-for-Android-Devices) | [`ARCHITECTURE.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Viewer-for-Android-Devices/blob/main/ARCHITECTURE.md) |
| [**IDE-Plugins**](https://github.com/ARKlight-Ecosystem/IDE-Plugins) | [`docs/README.md`](https://github.com/ARKlight-Ecosystem/IDE-Plugins/blob/main/docs/README.md), detailed [below](#ide-plugins-docs) |
| [**Skills**](https://github.com/ARKlight-Ecosystem/Skills) | [`README.md`](https://github.com/ARKlight-Ecosystem/Skills/blob/main/README.md) |

---

## ARKlight docs

These live in [ARKlight-Alpha](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs).
The ARKlight `main` repo carries `Foundational/`, `Implementation/` and `version history/`,
plus a temporary `syncing main with alpha branch/` folder that records the catch-up plan and
is removed once the sync is complete. `Proposals/`, `Backends/`, `Far Future Concern/` and
`reference/` exist only in ARKlight-Alpha.

Each ARKlight docs folder is one *state* in a lifecycle, not a topic. A doc moves from one
folder to the next as a decision is made:

| State | Folder | Leaves the folder when |
|---|---|---|
| Speculative, not proposed as work | [`Far Future Concern/`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs/Far%20Future%20Concern) | Picked up for real: graduates to `Backends/` or `Proposals/`. |
| Proposed, not yet decided | [`Proposals/`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs/Proposals) | Accepted (moves to `Implementation/`) or rejected (removed). |
| Accepted, staged, in flight | [`Implementation/`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs/Implementation), or [`Backends/`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs/Backends) for a specific backend | Every stage ships: the outcome is captured in version history and the changelog. |
| Shipped, user-facing summary | [`version history/`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs/version%20history) | Never. One file per shipped version. |
| Shipped, permanent design rationale | [`Foundational/`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/tree/main/docs/Foundational) | Never. Updated in place. |

The `new js backend proposal/` folder that used to sit alongside these is gone: the
vdom-vs-none decision was made (vdom, vendoring a bare `snabbdom` core), shipped as
`v0.054`, and its rationale now lives permanently in
[`Foundational/DESIGN-NOTES.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/DESIGN-NOTES.md).

### Foundational (permanent)

These files never leave their folder, so they are indexed file by file. Each folder's own
README is the complete list.
[Folder README](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/README.md).

| File | Covers |
|---|---|
| [`WHAT-ARKLIGHT-IS.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/WHAT-ARKLIGHT-IS.md) | The project's own definition, opening with "The Goal": framework-comparable developer experience while enforcing ARKlight's philosophy, for the Python and Education communities. |
| [`PITCH.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/PITCH.md) | The conversational pitch: compiler-first/runtime-last, the closed component vocabulary, user-defined components, downstream packaging (PWAs, `.ark` bundles, Android, Linux desktop), and ACC. |
| [`V1-DEFINITION.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/V1-DEFINITION.md) | What `v1.0 -- Stable compiler` means and where its scope ends: the web parts of the compiler only, not native backends, experimental features, or ACC. |
| [`ARCHITECTURE.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/ARCHITECTURE.md) | High-level design: how source is parsed, compiled to IR, and rendered by a backend, plus the milestone table. |
| [`SYSTEM-DESIGN-AGREEMENTS.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/SYSTEM-DESIGN-AGREEMENTS.md) | The "compiler first, runtime last" agreement: what the compiler owns vs. delegates, when it may specialize per target, and the four-question rule for new features. |
| [`GETTING-STARTED.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/GETTING-STARTED.md) | Install (pip and the Debian/Ubuntu package), the annotated repository layout, and the `pytest` workflow. |
| [`AUTHORING-GUIDE.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/AUTHORING-GUIDE.md) | The full public component, behavior, and state API reference. |
| [`CLI-REFERENCE.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/CLI-REFERENCE.md) | Every shipped `arklight` subcommand, its flags, and worked examples. |
| [`CONFIGURABILITY.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/CONFIGURABILITY.md) | The "reachability rule": which fixed internal values become a per-site kwarg or CLI flag, and which stay constants. |
| [`USER-DEFINED-COMPONENTS.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/USER-DEFINED-COMPONENTS.md) | Reusable components: props, default styling, macro and registry modes, component-owned state, scope boundaries. |
| [`PLATFORM-APIS.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/PLATFORM-APIS.md) | Settled design for the platform API layer (`PlatformAPI.notify`, `.clipboard_write`): compiler owns the interface, backends own the implementation, Web is the default. |
| [`ACC-CAPABILITIES.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/ACC-CAPABILITIES.md) | The ACC capability-discovery hook in `arklight/capabilities.py`: the `arklight.capabilities` entry-point contract and diagnostics. |
| [`EXPERIMENTAL-APIS.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/EXPERIMENTAL-APIS.md) | Unstable or opt-in APIs and their stability guarantees. |
| [`CAPABILITY-MATRIX.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/CAPABILITY-MATRIX.md) | What an interactive page can do today versus what is planned, read from the registries and source. ARKlight-Alpha only. |
| [`PROVIDER-SDK.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/PROVIDER-SDK.md) | Settled design record for `Provider`, the experimental interface for a site to declare an external runtime service. All six stages shipped. |
| [`DESIGN-NOTES.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/DESIGN-NOTES.md) | Rationale and trade-offs behind key design decisions. |
| [`DEPLOYMENT-CLI.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/DEPLOYMENT-CLI.md) | **Design only, not implemented.** The planned `arklight deploy` subcommand. |

### Everything else in ARKlight docs

These folders change as work ships: files move, graduate, or get deleted. So this page
links to each folder's own README, which is the source of truth, instead of copying a
file list that would go stale.

| Folder | What's in it | Index |
|---|---|---|
| Backends | Staging plans for the Android and desktop packaging backends. The old Neutralino.js plan has been removed outright (not just superseded) in favor of a purpose-built native desktop host/packager | [README](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Backends/README.md) |
| Proposals | Design proposals awaiting a decision, or accepted and staged: JS vocabulary, URL state, providers, the `arklight assistant` CLI, project knowledge, runtime error handling, the Platform API IR, the Erina language (`.rin`, filed as "Rei" and renamed 2026-12-05), and the alpha issue register, among others | [README](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Proposals/README.md) |
| Implementation | Rung-by-rung landing orders for accepted proposals | [README](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Implementation/README.md) |
| version history | The user-facing overview of each shipped `alpha` milestone | [README](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/version%20history/README.md) |
| Far Future Concern | Speculative backlog: KaiOS (two approaches), Windows Phone, the AVM/WASM sandbox, a second Erina class kind, and a not-yet-accepted, post-`v1.0` PocketBase-shaped data-service proposal | [README](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Far%20Future%20Concern/README.md) |
| reference | Vendored/reference material read for design purposes but not imported by any shipping code, e.g. a study copy of ELIZA behind the Rei compiler-narrator proposal | *(no folder README yet)* |

---

## C_ARKlight docs

The C compiler core (`libcarklight`). Status: work in progress. It tracks an earlier, frozen
ARKlight release by design.

| File | Covers |
|---|---|
| [`TERMINOLOGY.md`](https://github.com/ARKlight-Ecosystem/C_ARKlight/blob/main/docs/TERMINOLOGY.md) | Canonical: IR (the human-facing tree) vs. `.arklight` (its binary, machine-facing encoding). Read this first. |
| [`PROPOSAL.md`](https://github.com/ARKlight-Ecosystem/C_ARKlight/blob/main/docs/PROPOSAL.md) | The proposal and architecture: a C-ABI core carrying over only the stable subset of ARKlight. |
| [`ADDENDUM.md`](https://github.com/ARKlight-Ecosystem/C_ARKlight/blob/main/docs/ADDENDUM.md) | Revisions to the proposal: `.arklight`, the compile-time model, and modular-internal packaging. |
| [`IMPLEMENTATION.md`](https://github.com/ARKlight-Ecosystem/C_ARKlight/blob/main/docs/IMPLEMENTATION.md) | The staged plan for the C port, ordered so later stages never build on an unstable foundation. |
| [`ARKVM.md`](https://github.com/ARKlight-Ecosystem/C_ARKlight/blob/main/docs/ARKVM.md) | Design draft, not implemented: one name, two modes (`--minimal` / `--full`). |
| [`DESIGN-NOTES.md`](https://github.com/ARKlight-Ecosystem/C_ARKlight/blob/main/docs/DESIGN-NOTES.md) | Forward-looking notes on desktop and Android backends. Not a spec. |
| [`Think different, life easy/`](https://github.com/ARKlight-Ecosystem/C_ARKlight/tree/main/docs/Think%20different,%20life%20easy) | Quality system (TQM), allocation and disk I/O layer drafts, evolution-tracking notes, and a reference on how high-level language features compile to C. |

## ACC docs

[ARKlight Component Collections](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections):
the planned package and distribution system for components, actions, styles, and other extensions.
[Docs index](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections/blob/main/docs/README.md).

| File | Covers |
|---|---|
| [`acc-foundational-design.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections/blob/main/docs/design/acc-foundational-design.md) | What ACC is: the package and capability model, discovery via Python entry points, versioning, trust boundaries. |
| [`BUILD-TIME-ECOSYSTEM.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections/blob/main/docs/design/BUILD-TIME-ECOSYSTEM.md) | Why ACC sits beside the compiler rather than inside it. |
| [`IMPLEMENTATION-LADDER.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections/blob/main/docs/design/IMPLEMENTATION-LADDER.md) | The staged plan for ACC's first capability and component packages. |

## IDE-Plugins docs

[IDE-Plugins](https://github.com/ARKlight-Ecosystem/IDE-Plugins): editor integrations, all thin
clients over `arklight search --serve`. VS Code is the reference build; JetBrains, Neovim,
Sublime Text and Zed are stubs.
[Docs index](https://github.com/ARKlight-Ecosystem/IDE-Plugins/blob/main/docs/README.md).

| File | Covers |
|---|---|
| [`PROTOCOL.md`](https://github.com/ARKlight-Ecosystem/IDE-Plugins/blob/main/docs/foundational/PROTOCOL.md) | The wire protocol: line-delimited JSON over stdio, `search` and `accept`. |
| [`WHY-NOT-LSP.md`](https://github.com/ARKlight-Ecosystem/IDE-Plugins/blob/main/docs/foundational/WHY-NOT-LSP.md) | Why this is not the Language Server Protocol. |
| [`USAGE-RANKING.md`](https://github.com/ARKlight-Ecosystem/IDE-Plugins/blob/main/docs/foundational/USAGE-RANKING.md) | What the `accept` operation is for: usage-aware re-ranking. |
| [`LICENSE-GATE.md`](https://github.com/ARKlight-Ecosystem/IDE-Plugins/blob/main/docs/foundational/LICENSE-GATE.md) | Handling the license-acceptance startup failure of a from-source install. |

## ARKlight Viewer docs

[`ARCHITECTURE.md`](https://github.com/ARKlight-Ecosystem/ARKlight-Viewer-for-Android-Devices/blob/main/ARCHITECTURE.md):
the implementation architecture of the Android app that opens `.ark` bundles as a native
file association.

---

## Suggest a feature

This repository accepts pull requests for feature requests and suggestions that respect
ARKlight's philosophy: **compiler first, runtime last**. Write your idea as a Markdown
document and open a pull request. Maintainers decide what is accepted.

A proposal is easiest to accept when it answers, in its own words:

- **What work does the compiler do, and what is left for the browser?** Read the
  [four-question rule](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha/blob/main/docs/Foundational/SYSTEM-DESIGN-AGREEMENTS.md)
  first.
- **How does a mistake fail?** Loudly at build time, not silently in the browser.
- **What does it add to the shipped output?** Only what a given site actually uses.
- **Does it ever execute a string as code?** It must not.

Accepted ideas follow the lifecycle above: proposed, then accepted and staged, then shipped.

## Keeping this index current

Each fact has one home. This page links; it does not copy. Foundational docs are listed
file by file because they never leave their folder. Every other folder is linked through
its own README, so a file that moves or is deleted only needs updating in one place.
When a link here breaks, fix the index in the same change that moved the doc.

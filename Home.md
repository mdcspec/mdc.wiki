# MDC: Markdown Checklists

Design, research, and planning notes for MDC. The normative spec and tooling live in the [repository](https://github.com/mdcspec/mdc).

**MDC (Markdown Checklists)** is a proposed open format for checklists that live in ordinary markdown files. Every MDC document is a byte-for-byte valid [GitHub-flavored markdown](https://github.github.com/gfm/) file that renders correctly on GitHub, GitLab, VS Code, and Obsidian with zero tooling, and, for tools that opt in, it is also a parseable, mutable data structure: items carry stable IDs, assignees, due dates, typed dependencies, and verification hooks in a single trailing [Pandoc-style attribute block](https://pandoc.org/MANUAL.html#extension-attributes), and a small CLI can check, claim, and edit items with deterministic one-line diffs. `- [ ] item` with no attributes is already a complete MDC item; every feature beyond that is opt-in metadata.

The canonical filename is the double extension `*.mdc.md` (the [RFC 7764](https://www.rfc-editor.org/rfc/rfc7764) variant-prefix pattern), and the authoritative signal is in-band: a file is an MDC document if and only if its YAML frontmatter contains the `mdc:` version key. A companion derived layer, [`.mddb`](MDDB-Concept-Sketch), is named and bounded but deliberately unspecified: a relational projection built *from* `.mdc` sources, never a second source of truth.

## Start here

Read in this order; each step assumes the ones before it.

1. [Landscape Map](Landscape-Map): the territory and where MDC sits in it.
2. [MDC Format Sketch (v0)](https://github.com/mdcspec/mdc/blob/main/docs/spec/mdc-format-sketch.md): the design itself: principles, syntax, conformance levels.
3. [Risks, Critiques, and Open Questions](Risks-Critiques-and-Open-Questions): the red-team view; read before getting attached.
4. [MVP Definition](MVP-Definition): the smallest buildable slice and its milestone graph.
5. [Experiment Plan](Experiment-Plan): how we find out whether anyone wants this before building more.

## Vision

- **[What MDC Could Unlock](What-MDC-Could-Unlock)**: the vision anthology across five analytical lenses (the human-AI shared task substrate, the tooling universe, vertical use cases, community strategy, philosophical foundations), each with what it unlocks and who cares, concluding with the coding-agent beachhead recommendation.
- **[Risks, Critiques, and Open Questions](Risks-Critiques-and-Open-Questions)**: the red-team ledger of seven named failure modes rated for likelihood and severity with dodge conditions, the steelman narrow version that survives, and the open-questions register.

## Planning

- **[MVP Definition](MVP-Definition)**: the smallest buildable slice: the one-sentence MVP test, a non-goals table, the six components, user stories, success criteria, and a dependency-ordered milestone graph (M0–M7) with no calendar timeline.
- **[Experiment Plan](Experiment-Plan)**: four falsifiable hypotheses, each with a cheap experiment and pre-registered success/kill signals, plus dogfooding plans and community probes, sequenced by dependency with a decision table.
- **[Standardization Roadmap](Standardization-Roadmap)**: the path from v0 toward a frozen spec and governance handoff.
- **[Launch Sequencing](Launch-Sequencing)**: the killer-app sequencing decision and the distribution-event framing of the public launch.
- **[Dogfood Findings](Dogfood-Findings)**: what running the project on its own `.mdc` files surfaced.
- **[V2 CLI Ergonomics Gameplan](V2-CLI-Ergonomics-Gameplan)**: the plan for the CLI's verb surface and ergonomics.
- **[M0 Namespace Checklist](M0-Namespace-Checklist)**: the dependency-ordered namespace actions secured before any public announcement.
- **[IANA Registration](IANA-Registration)**: the drafted `variant=mdc` registration for the IANA Markdown Variants registry.

## Research

Evidence-gathering with verified sources.

- **[Landscape Map](Landscape-Map)**: the start-here synthesis of the full territory (plain-text checklist dialects, runnable-document systems, AI-agent task formats, and markdown-as-database tooling), ending with a positioning statement and the namespace decisions.
- **[Prior Art: Checklist and Task Syntaxes](Prior-Art-Checklist-Formats)**: the four families of checklist/task formats with syntax, semantics, and adoption data, culminating in a feature-ceiling matrix and a gap analysis of ten capabilities no existing format expresses.
- **[Prior Art: Markdown as a Database](Prior-Art-Markdown-Databases)**: the markdown-as-database landscape across its two dominant architectures (index-and-query tools and sidecar view definitions), plus the schema-typing axis and the Notion lock-in counterexample, with eight lessons for the deferred `.mddb` companion.
- **[Standards Adoption Lessons](Standards-Adoption-Lessons)**: how markdown-adjacent standards win or lose, distilled into ten sourced lessons and converted into a dependency-sequenced launch checklist.
- **[Extension and Naming Conflicts: The .mdc Dossier](Extension-Naming-Conflicts)**: the verified dossier on every extension and acronym collision, with a severity table, the RFC 7763/7764 IANA variant-registry path, and the canonical decision to cede bare `.mdc` and ship `*.mdc.md` with in-band identity.

## Spec

Design sketches, not specifications: nothing here is normative yet.

- **[.mddb Concept Sketch: The Markdown Database Layer](MDDB-Concept-Sketch)**: the deferred derived relational layer over `.mdc` sources: five data-model positions, the one-way L1 JSON contract, the rationale for MVP deferral, and the explicit trigger conditions that would activate design work.

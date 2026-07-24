---
name: project-diagram
description: Draw a codebase as a visual map — a self-contained HTML report a non-coder can read. Use when the user wants a map, diagram, or overview of how a project fits together; when a proposed plan or refactor should be drawn as an overlay on that map; or when another skill (wayfinder, grill-me, grill-with-docs) offers to draw a plan.
argument-hint: "[plan file or the plan in prose — omit for an as-is map of the current repo]"
---

# Project Diagram

Draw how a project fits together as one self-contained HTML report, written for **the
Visitor** — a curious reader who is not an experienced coder. Every sentence in the
report must survive the Visitor. Two modes:

- **As-is** (default): map the current repo — overview map with labeled seams, the seams
  worth knowing, the one key concept, a plain-language card per module, a "what it's
  built with" technology-stack table, and 1–2 "follow an action" walkthroughs.
- **Plan overlay**: the same as-is report with a proposed plan drawn onto it — new,
  changed, and removed pieces marked in place on the one map the reader already knows
  how to read.

## Mode: the argument is the plan, path or prose

- **No argument** → as-is mode on the current repo (cwd; the repo is never passed
  explicitly).
- **Argument names a readable file** (wayfinder map, spec, CONTEXT.md, a grilling
  session's decisions file) → plan mode; read that file as the plan source.
- **Any other non-empty argument** → plan mode; the argument text IS the plan.

Plan sources are free-form markdown/prose. Extract the concrete proposed changes;
anything explicitly marked undecided or out-of-scope is not drawn.

## Process

### 1. Explore the repo

Read the repo's own docs first (README, CLAUDE.md, CONTEXT.md) — they name the
subsystems, the vocabulary, and often the load-bearing concept. Then use the Agent tool
with `subagent_type=Explore` to walk the import graph: entry points, what imports what,
what actually crosses each seam (data, calls, files), which outside tools and on-disk
stores the code drives.

**Bound the exploration by the map, not the repo.** A finished map holds roughly 10–25
modules in at most ~8 subsystems — more boxes and it stops being readable. Pick module
granularity to hit that budget:

- Small repo (≲25 significant source files): a module is a file.
- Larger repo: a module is a directory or package that works as a team; split one into
  files only where the report's story needs the detail (the subsystem a plan touches,
  the hot path an action follows).

Stop reading when every module card can be written — one Visitor-readable sentence plus
`talks to` / `speaks` / `when`. That takes entry points, imports/exports, and doc
comments; it does not take function bodies.

While exploring, collect the report's editorial ingredients:

- **The key concept** — the one idea the codebase hangs on (a core invariant, a split
  like "two clocks", a central data shape). Every repo has one; find it.
- **The stack** — read the manifest, then note what the manifest can't show: runtime,
  languages, rendering tech, storage formats, driven tools, external services (the
  category vocabulary is in HTML-REPORT.md § "What it's built with").
- **1–2 main user actions** for the walkthrough diagrams — the actions the project
  exists to perform.

### 2. Nickname the modules

Coin a Capital Name nickname for every module (Front Desk, Vault, Metronome, …) — a
plain-language role, not a restatement of the filename. Use the nicknames everywhere:
map nodes, cards, prose, sequence participants. If the coined names would help future
sessions, offer them into the target repo's `CONTEXT.md` glossary via `/domain-modeling`
— the only repo write this skill ever offers; everything else stays out of the repo.

### 3. Write the report

Follow [HTML-REPORT.md](HTML-REPORT.md) — the locked scaffold, layer templates, module
card template, plan-overlay marks, and the Mermaid/pan-zoom gotchas. Write the file to
the OS temp dir (`%TEMP%` on Windows, else `$TMPDIR`/`/tmp`) as
`<tmpdir>/project-diagram-<repo>-<yyyy-mm-dd>.html`.

Done when all six layers are present in order and every module from step 1 has both a
map node and a card.

### 4. Verify, open, clean up

Mermaid fails quietly — a syntax slip renders an error box or nothing, so verify before
handing over:

- Serve the report over localhost (browser automation tools reject `file://`). Use the
  repo's own Node if it ships one, else any local runtime already present — a one-liner
  static server is enough.
- Screenshot with a browser tool and check: overview map rendered (no Mermaid error
  box), legend and cards present; expand one action section and check the sequence
  rendered. In plan mode also check the plan marks and the extended legend row. If no
  browser tool is available, say so and re-check every Mermaid block against the
  gotchas in HTML-REPORT.md instead.
- Kill the server. Delete verification screenshots — they land in `<cwd>\.playwright-mcp`
  and the repo root. The target repo stays untouched (except an accepted CONTEXT.md
  glossary offer).
- Open the report for the user (`start` on Windows, `open` on macOS, `xdg-open` on
  Linux) and tell them the absolute path.

Done when the report is open, verified rendering, the path is reported, and no stray
file is left in the target repo.

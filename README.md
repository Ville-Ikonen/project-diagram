# project-diagram

A [Claude Code](https://claude.com/claude-code) skill that draws a codebase as a visual
map — one self-contained HTML report with a pannable overview diagram, plain-language
module cards, a technology-stack table, and "follow an action" walkthroughs. Written for
a reader who is **not an experienced coder**.

![The overview map the skill drew for Express 5](docs/express-map.png)

*The map above is the skill's real output for [expressjs/express](https://github.com/expressjs/express)
— open the full report at [`docs/project-diagram-express-2026-07-22.html`](docs/project-diagram-express-2026-07-22.html)
(download and open locally; it's one file, everything inlined except CDN scripts) and pan
around, expand the walkthroughs, toggle the tech chips.*

## What you get

One HTML file in your temp directory, auto-opened, with six locked layers:

1. **Overview map** — a pannable Mermaid flowchart: modules with plain-language
   nicknames, pastel subsystem groups, every arrow labeled with the one thing that
   crosses that seam, dark nodes for outside tools, cylinders for files on disk.
   Click a box to open its file in VS Code. Export as PNG.
2. **Seams worth knowing** — the 3–6 boundaries where the interesting hand-offs happen.
3. **Key-concept spotlight** — the one idea the codebase hangs on, drawn.
4. **Module cards** — one per module: what it does, who it talks to, what formats it
   speaks, when it runs. No jargon.
5. **What it's built with** — the whole technology stack as one category-grouped table:
   what each thing is in plain language, and who uses it for what.
6. **Follow an action** — sequence diagrams tracing 1–2 real user actions through the
   modules, collapsed until you want them.

Two modes:

- **As-is** (default): map the current repo.
- **Plan overlay**: hand it a plan — a file or plain prose — and it draws the same map
  with new / changed / removed pieces marked in place, so a proposal can be *seen*
  before it's built.

## Install

With the [skills CLI](https://skills.sh) (same installer Matt Pocock's skills use):

```bash
npx skills@latest add Ville-Ikonen/project-diagram      # current project
npx skills@latest add Ville-Ikonen/project-diagram -g   # globally, for every project
```

Or clone it directly into your Claude Code skills directory:

```bash
# macOS / Linux
git clone https://github.com/Ville-Ikonen/project-diagram ~/.claude/skills/project-diagram

# Windows (PowerShell)
git clone https://github.com/Ville-Ikonen/project-diagram $env:USERPROFILE\.claude\skills\project-diagram
```

Either way, `/project-diagram` appears in your next Claude Code session.

## Use

```
/project-diagram                          # as-is map of the current repo
/project-diagram path/to/plan.md          # plan overlay from a file
/project-diagram "split the parser into a lexer and a validator, drop the old regex path"
                                          # plan overlay from prose
```

The report lands in your OS temp directory as
`project-diagram-<repo>-<date>.html` and opens automatically. The target repo is never
written to — the only thing the skill ever offers to write is a glossary of the coined
module nicknames into your `CONTEXT.md`, and only if you accept.

### Requirements

- Claude Code with skills enabled — nothing to build, the skill is just markdown.
- Optional but recommended: a browser-automation MCP tool (e.g.
  [Playwright MCP](https://github.com/microsoft/playwright-mcp)). The skill uses it to
  verify the report actually renders before handing it to you — Mermaid fails silently,
  so unverified diagrams sometimes ship broken. Without such a tool the skill falls back
  to a static re-check of every diagram block.

## Wiring into other skills (optional)

This skill is built to sit alongside
[Matt Pocock's skills](https://github.com/mattpocock/skills). It runs standalone, but it
shines at the end of a planning conversation — when a plan exists and someone asks "so
what does this actually change?". If you use those skills, add a one-line offer at the
natural moment:

**`grill-me/SKILL.md`** and **`grill-with-docs/SKILL.md`** — after the grilling loop:

```markdown
When the grilling reaches shared understanding, ask whether to draw the plan. On yes,
write the session's decisions to a temp markdown file and invoke `/project-diagram`
with that file's path.
```

**`wayfinder/SKILL.md`** — as a final step of chart mode:

```markdown
6. **Offer the diagram.** Ask whether to draw the destination and planned route; on
   yes, invoke `/project-diagram` with the map's file path.
```

The skill's own description already tells the model it may be invoked by these skills,
so the offers fire without further glue.

## How it works

`SKILL.md` is the process: explore the repo (bounded by what fits on a readable map —
10–25 modules, ≤8 subsystems), coin a plain-language nickname per module, write the
report, verify it renders, clean up. `HTML-REPORT.md` is the format: a locked, debugged
scaffold (pan/zoom wiring, lazy sequence rendering, PNG export) plus the conventions for
every layer — and a Gotchas section where each entry cost real debugging time.

## Credits

Built to sit on top of [Matt Pocock's skills](https://github.com/mattpocock/skills)
(MIT). The self-contained-HTML-report medium is inspired by his
`improve-codebase-architecture` skill; the map conventions, scaffold, and report layers
grew out of using and debugging this skill against real repos.

## License

[MIT](LICENSE)

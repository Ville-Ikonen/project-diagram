# HTML Report Format

One self-contained HTML file: Tailwind + Mermaid + svg-pan-zoom via CDN, written to the
OS temp dir, auto-opened. The reader is **not an experienced coder** — every sentence in
the report must survive that reader.

Layer order is locked:

1. **Overview map** — pannable Mermaid flowchart, subsystem groups, every edge labeled.
2. **Seams worth knowing** — short list naming the boundaries where the interesting
   hand-offs happen. Collapsible (`<details class="action" open>`), **open by default**.
3. **Key-concept spotlight** — the one idea the codebase hangs on, drawn as its own
   section (side-by-side cards, a band, whatever fits the concept).
4. **Module cards** — one per module, tinted to match its subsystem's map color.
5. **What it's built with** — one category-grouped table of the whole technology stack
   (runtime, languages, rendering tech, media tools, storage formats, external
   services — libraries included): what each is in plain language, and who uses it
   (Nicknames + file links).
6. **"Follow an action" sequence diagrams** — collapsed by default, one per main user
   action.

## Scaffold

The head and script block below are the working, debugged wiring — reuse them verbatim,
swapping only the `ACTOR` table and ids. Everything hard-won lives here: the Ctrl-gated
wheel zoom, the fullscreen re-fit, lazy sequence rendering, and actor coloring.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<title>{{repo}} — how it fits together</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdn.jsdelivr.net/npm/svg-pan-zoom@3.6.2/dist/svg-pan-zoom.min.js"></script>
<script type="module">
  import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
  mermaid.initialize({ startOnLoad: false, theme: "neutral", securityLevel: "loose",
    flowchart: { curve: "basis" },
    sequence: { mirrorActors: false, wrap: true, width: 220, actorMargin: 60,
                boxMargin: 12, noteMargin: 14, messageMargin: 50 } });
  await mermaid.run();

  // Pan/zoom on the overview map only — sequence diagrams fit on screen.
  const svg = document.querySelector("#mapCard svg");
  if (svg) {
    svg.removeAttribute("style");          // Mermaid's inline style fights svg-pan-zoom
    svg.setAttribute("width", "100%");
    svg.setAttribute("height", "100%");
    const pz = svgPanZoom(svg, {
      panEnabled: true, zoomEnabled: true, dblClickZoomEnabled: true,
      mouseWheelZoomEnabled: false,   // enabled only while Ctrl is held, so plain scroll still scrolls the page
      fit: true, center: true, minZoom: 0.3, maxZoom: 10, zoomScaleSensitivity: 0.3,
    });
    window.addEventListener("keydown", (e) => { if (e.key === "Control") pz.enableMouseWheelZoom(); });
    window.addEventListener("keyup",   (e) => { if (e.key === "Control") pz.disableMouseWheelZoom(); });
    window.addEventListener("blur",    ()  => pz.disableMouseWheelZoom());
    document.getElementById("zin").onclick    = () => pz.zoomIn();
    document.getElementById("zout").onclick   = () => pz.zoomOut();
    document.getElementById("zreset").onclick = () => { pz.resetZoom(); pz.center(); };
    // Tech-chip toggle: pure CSS hide — the map never reflows, pan/zoom state survives.
    const mapCard = document.getElementById("mapCard");
    document.getElementById("ztech").onclick = (e) => {
      mapCard.classList.toggle("hide-tech");
      e.currentTarget.classList.toggle("opacity-40");
    };
    // Full-screen (both modes): re-fit on enter AND exit, after the resize settles.
    const wrap = document.getElementById("mapWrap");
    document.getElementById("zfull").onclick = () =>
      document.fullscreenElement ? document.exitFullscreen() : wrap.requestFullscreen();
    document.addEventListener("fullscreenchange", () =>
      setTimeout(() => { pz.resize(); pz.fit(); pz.center(); }, 100));

    // Save the map as a PNG (2x). File System Access API lets the user pick the
    // location; falls back to a plain download, and to .svg if rasterizing fails.
    document.getElementById("zexport").onclick = async () => {
      const vp = svg.querySelector(".svg-pan-zoom_viewport") || svg;
      const bb = vp.getBBox();
      const pad = 24;
      const w = bb.width + pad * 2, h = bb.height + pad * 2;
      const clone = svg.cloneNode(true);
      const cvp = clone.querySelector(".svg-pan-zoom_viewport");
      if (cvp) cvp.removeAttribute("transform");   // undo pan/zoom for the export
      clone.removeAttribute("style");
      if (mapCard.classList.contains("hide-tech"))   // export matches what's on screen
        clone.querySelectorAll(".techchip").forEach((el) => el.remove());
      clone.setAttribute("width", w);
      clone.setAttribute("height", h);
      clone.setAttribute("viewBox", (bb.x - pad) + " " + (bb.y - pad) + " " + w + " " + h);
      const extra = document.createElementNS("http://www.w3.org/2000/svg", "style");
      extra.textContent = ".nodeLabel{font-size:1.2rem;line-height:1.3}.edgeLabel{font-size:.85rem}.cluster-label span{font-size:1.1rem;font-weight:600}.techchip{font-family:ui-monospace,monospace;font-size:.7rem;background:#e2e8f0;color:#334155;border-radius:4px;padding:0 4px}";
      clone.insertBefore(extra, clone.firstChild);
      const xml = new XMLSerializer().serializeToString(clone);
      const svgBlob = new Blob([xml], { type: "image/svg+xml;charset=utf-8" });
      async function save(blob, name, mime, ext) {
        if (window.showSaveFilePicker) {
          try {
            const fh = await showSaveFilePicker({ suggestedName: name,
              types: [{ description: ext.toUpperCase() + " image", accept: { [mime]: ["." + ext] } }] });
            const ws = await fh.createWritable(); await ws.write(blob); await ws.close();
            return;
          } catch (e) { if (e.name === "AbortError") return; /* else fall through */ }
        }
        const a = document.createElement("a");
        a.href = URL.createObjectURL(blob);
        a.download = name;
        a.click();
        setTimeout(() => URL.revokeObjectURL(a.href), 5000);
      }
      try {
        // data: URL, not blob: — Chromium taints the canvas for blob-URL SVGs
        // containing foreignObject (Mermaid's HTML labels), but not data: URLs.
        const url = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(xml);
        const img = new Image();
        await new Promise((res, rej) => { img.onload = res; img.onerror = rej; img.src = url; });
        const scale = 2;
        const canvas = document.createElement("canvas");
        canvas.width = Math.ceil(w * scale);
        canvas.height = Math.ceil(h * scale);
        const ctx = canvas.getContext("2d");
        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
        const png = await new Promise((res) => canvas.toBlob(res, "image/png"));
        if (!png) throw new Error("rasterize failed");
        await save(png, "{{repo}}-map.png", "image/png", "png");
      } catch (e) {
        await save(svgBlob, "{{repo}}-map.svg", "image/svg+xml", "svg");
      }
    };
  }

  // Sequence-diagram actors: same colors as the map, click to open the file.
  // One entry per participant nickname; dark:true for external tools.
  const ACTOR = {
    "{{Nickname}}": { fill: "{{subsystem pastel}}", file: "{{repo-relative path}}" },
    "{{External}}": { fill: "#1e293b", dark: true },
  };
  function decorate(svgEl) {
    svgEl.querySelectorAll("text").forEach((t) => {
      const name = t.textContent.trim();
      const key = Object.keys(ACTOR).find((k) => name.startsWith(k));
      if (!key) return;
      const g = t.closest("g");
      const rect = g && g.querySelector("rect");
      if (!rect) return;
      const a = ACTOR[key];
      rect.style.fill = a.fill;
      rect.style.stroke = a.dark ? "#0f172a" : "#94a3b8";
      if (a.dark) {   // must set tspan fills too or the text stays black on black
        t.style.fill = "#f1f5f9";
        t.querySelectorAll("tspan").forEach((sp) => { sp.style.fill = "#f1f5f9"; sp.setAttribute("fill", "#f1f5f9"); });
      }
      if (a.file) {
        g.style.cursor = "pointer";
        g.addEventListener("click", () => { location.href = "vscode://file/{{abs repo root}}/" + a.file; });
      }
    });
  }
  // Each action diagram renders the first time its section is expanded
  // (Mermaid can't measure inside a closed <details>).
  document.querySelectorAll("details.action").forEach((d) => {
    d.addEventListener("toggle", async () => {
      if (!d.open) return;
      const pre = d.querySelector("pre.mermaid-lazy");
      if (!pre) return;
      pre.classList.remove("mermaid-lazy");
      pre.classList.add("mermaid");
      await mermaid.run({ nodes: [pre] });
      const s = pre.querySelector("svg");
      if (s) decorate(s);
    });
  });
</script>
<style>
  .mermaid { display: flex; justify-content: center; }
  .mermaid svg { max-width: 100%; height: auto; }
  #mapCard { display: block; height: 100%; margin: 0; }
  #mapCard svg { max-width: none; height: 100%; }
  #mapCard svg .node { cursor: pointer; }
  #mapCard .nodeLabel { font-size: 1.2rem; line-height: 1.3; }
  #mapCard .edgeLabel { font-size: 0.85rem; }
  #mapCard .cluster-label span { font-size: 1.1rem; font-weight: 600; }
  #mapCard .techchip { font-family: ui-monospace, monospace; font-size: 0.7rem;
    background: #e2e8f0; color: #334155; border-radius: 4px; padding: 0 4px; }
  #mapCard.hide-tech .techchip { display: none; }
  a.srclink { text-decoration: underline dotted; text-underline-offset: 2px; }
  a.srclink:hover { color: #4f46e5; }
  /* loop frames in sequence diagrams: orange so they stand out */
  .mermaid svg .loopLine { stroke: #ea580c !important; }
  .mermaid svg .labelBox { fill: #ffedd5 !important; stroke: #ea580c !important; }
  .mermaid svg .labelText, .mermaid svg .labelText > tspan,
  .mermaid svg .loopText, .mermaid svg .loopText > tspan { fill: #ea580c !important; }
  /* collapsible action sections */
  details.action summary { cursor: pointer; list-style: none; }
  details.action summary::-webkit-details-marker { display: none; }
  details.action summary .chev::before { content: "+"; }
  details.action[open] summary .chev::before { content: "\2212"; }
</style>
</head>
<body class="bg-stone-50 text-slate-900 font-sans">
<main class="max-w-5xl mx-auto px-6 py-12 space-y-16">
  <header>…</header>
  <section id="map">…</section>          <!-- layer 1 + seams worth knowing -->
  <section id="concept">…</section>      <!-- key-concept spotlight -->
  <section id="modules">…</section>      <!-- layer 2: cards -->
  <section id="actions">…</section>      <!-- layer 3: follow an action -->
  <footer class="border-t border-slate-200 pt-6 text-xs text-slate-400">…</footer>
</main>
</body>
</html>
```

## Header & legend

`font-serif text-4xl` repo name + "how it fits together", then 2–4 plain sentences on
what the project does for its user — the elevator pitch, not the architecture. Then a
legend row (`flex flex-wrap gap-x-6` over a top border) with swatches:

- solid box = module — one file (or folder), one job
- pastel block = subsystem — modules that work as a team
- mono `label` chip = arrow label — the one thing that crosses that seam
- dark block = outside tool the project drives
- dashed box = files on disk
- small mono chip inside a module box = an outside technology that module drives
  (the map's `tags` button hides them)

In plan mode the legend row extends with the three plan states (see Plan overlay).

## Layer 1 — the overview map

A `relative rounded-lg border bg-white p-4 pb-12 h-[75vh] overflow-hidden` card
(`id="mapWrap"`) holding `<pre class="mermaid" id="mapCard">`, a top-right button group
(`+` `−` `reset` `tags` `⛶` `save PNG`, ids `zin zout zreset ztech zfull zexport`), and a
bottom-center hint chip: "drag to move · Ctrl+scroll or buttons to zoom · click a box
to open its file in VS Code". The `pb-12` matters: the hint chip overlays the card's
bottom edge, and without the reserved padding the fitted map's lowest nodes hide
behind it.

Mermaid `flowchart LR` conventions:

- One `subgraph` per subsystem, pastel-filled via
  `style <id> fill:#eef2ff,stroke:#c7d2fe` — a different pastel family per subsystem
  (stone/indigo/green/yellow/blue/purple…). Cards reuse these tints.
- Node label = `"<b>Nickname</b><br/>filename"`.
- **Tech chips**: a module that directly drives an outside library or tool carries one
  small chip per technology after its filename —
  `"<b>Projectionist</b><br/>driver.js<br/><span class='techchip'>puppeteer</span>"`
  (single quotes inside the label). Libraries and driven tools only — never languages
  or storage formats, which would repeat on every node. Modules that use nothing
  outside stay clean, and skip the chip when the module already has a labeled edge to
  that technology's dark node — the edge already says it. The `ztech` button toggles chip visibility (class `hide-tech` on
  `#mapCard`), **visible by default**; the map deliberately does not reflow on toggle —
  layout, pan, and zoom survive, the node just keeps its rendered size.
- External tools: plain nodes with
  `classDef ext fill:#1e293b,stroke:#0f172a,color:#f1f5f9`.
- On-disk stores: cylinders `[("…")]` with
  `classDef store fill:#ffffff,stroke:#94a3b8,stroke-dasharray:4 4`.
- **Every edge is labeled** with the one thing that crosses that seam — a function name,
  a file format, a click. An unlabeled arrow is an unfinished thought.
- Literal angle brackets in node/edge labels (`projects/<name>/`, generics) must use
  Mermaid's entity codes: `projects/#lt;name#gt;/` — never `&lt;`/`&gt;` (see Gotchas).
- `click <id> href "vscode://file/<abs path>"` per module node — **exactly one space**
  between the node id and `href` (more breaks the click silently), and `vscode://`, not
  `file://` (browsers reject it).

## Seams worth knowing

Under the map, a white card wrapped in `<details class="action" open>` — collapsible
via the same chevron treatment as the action sections, but **open by default** (the
summary holds the chev box + "Seams worth knowing"; the lazy-render toggle handler
ignores it because it contains no `mermaid-lazy` block). Inside: `<ul>` of 3–6 items,
each a mono chip with the seam's name
(the function/constant/format that IS the seam) plus one sentence a non-coder can
follow: what the seam guarantees, said concretely ("all bars-to-frames math lives in the
Metronome; nobody does the math themselves").

## Key-concept spotlight

Its own numbered section: the one idea the codebase hangs on. Draw it — side-by-side
tinted cards for a duality, a band diagram for layers — plus a tinted summary strip
saying how the concept resolves in practice. Prose rules apply: no jargon, concrete
questions and answers.

## Layer 2 — module cards

Grouped by subsystem: an uppercase-tracking heading per group ("Front doors — receive
every click, do nothing themselves"), then a `grid md:grid-cols-2` (or `-3`) of cards.
Card background/border tinted to the subsystem's map pastel (`bg-green-50/70
border-green-200`). Card template:

```html
<div class="rounded-lg border border-green-200 bg-green-50/70 p-5 space-y-2">
  <div class="flex items-baseline gap-2">
    <h4 class="font-semibold text-lg">Nickname</h4>
    <a class="srclink font-mono text-xs text-slate-500" href="vscode://file/...">file.js</a>
  </div>
  <p class="text-sm text-slate-600">One jargon-free sentence: what it does and why it exists.</p>
  <p class="text-xs text-slate-500"><span class="uppercase tracking-wider">talks to</span> · other Nicknames</p>
  <p class="text-xs text-slate-500"><span class="uppercase tracking-wider">speaks</span> · concrete formats — JSON over HTTP, .jsonl lines, raw pipes, DevTools protocol</p>
  <p class="text-xs text-slate-500"><span class="uppercase tracking-wider">when</span> · what user action or condition triggers it</p>
</div>
```

`talks to` names Nicknames, never filenames. `speaks` names formats a reader could
recognize on disk or on the wire. `when` ties the module back to something the user does.

## What it's built with

Between the module cards and the action walkthroughs, its own numbered section: **one**
white-card table of the project's whole technology stack — the stack view and the
libraries table are the same table, never siblings. Scan a fixed category vocabulary
and drop the categories that come up empty:

- **Runtime / platform** — Node, browser, JVM… — including how it arrives (vendored?
  system-installed?).
- **Languages** — what the code is written in.
- **Rendering / UI tech** — what draws the pixels (WebGL, DOM, a terminal…).
- **Media & processing tools** — converters, analyzers, and drivers the project runs
  (ffmpeg, a bundled browser…).
- **Data & storage formats** — what lands on disk or crosses the wire (.json, .jsonl,
  MP4…).
- **External services / AI** — anything beyond the machine or on a subscription.

Categories render as small uppercase-tracking group-header rows inside the table.
Three columns, unchanged from the proven libraries pattern:

- **Technology** — mono name + a muted major-version chip where a version exists (npm
  libraries, the runtime — not JavaScript or MP4).
- **What it is** — one plain-language sentence a non-coder can follow ("the universal
  video/audio converter"), never the package's own tagline.
- **Who uses it, and for what** — Nicknames with `srclink` file links; name the concrete
  job each user does with it. "Only the X uses it" is worth saying when true — sole-user
  seams are load-bearing facts.

npm libraries (read the manifest — `package.json`, `requirements.txt`, `Cargo.toml`, …)
are ordinary rows under their categories. Non-library technology gets the same full
treatment: driven CLIs, bundled browsers, and AI services are real rows in their
categories, never a footnote paragraph below the table.

## Layer 3 — follow an action

One `<details class="action">` per action, collapsed, with a summary row: the `chev`
box (styled by the scaffold CSS) + "You press **Export** in the Mix Editor" with the
action word in a tinted chip. Inside: an `overflow-x-auto` div holding
`<pre class="mermaid-lazy">` (NOT `mermaid` — the toggle handler renders it), then a
short prose paragraph with the one non-obvious fact the diagram can't show.

`sequenceDiagram` conventions: participants as `Nickname (file.js)` so `decorate()`
matches on the nickname prefix; every message a plain-language step; `loop` frames for
repetition (styled orange by the scaffold); `Note over` for side effects. Detail is
welcome here — this is the layer that rewards close reading.

## Plan overlay (plan mode only)

The as-is report plus, in place — never a side-by-side. **Dashed border = planned; hue =
fate; a word tag is always present** (color is never the only signal).

On the map:

- **New module**: dashed emerald border (`style <id> fill:#ecfdf5,stroke:#059669,
  stroke-width:3px,stroke-dasharray:6 4`), label suffix `· new`.
- **Changed module** (kept but modified): dashed amber border (`stroke:#d97706`,
  dashed), keeps its subsystem pastel fill, label suffix `· changes`.
- **Removed module**: all slate — `fill:#f1f5f9,stroke:#cbd5e1,color:#94a3b8` — nickname
  struck through (Mermaid labels accept `<s>`), label suffix `· goes away`.
- **Edges**: emerald for brand-new seams, amber where an existing seam's crossing
  changes; labels still name what crosses.
- The dashed-planned vs dashed-disk-store rhyme is fine — shape (box vs cylinder)
  carries the difference.
- Legend row extends with the three plan states, same swatch treatment.

Below the map:

- **"What the plan changes"** — new section directly under the map: one plain-language
  bullet per change (new / changed / removed), naming affected modules by Nickname.
- **Module cards**: new modules get real cards (pale emerald tint, dashed border, a
  "new" badge); changed modules keep their card plus one amber-tinted line
  `Planned: …what changes…`; removed modules' cards grey out with a struck title.
- **Sequence diagrams**: redrawn only where the plan alters that action's flow, with
  new/changed messages in the accent colors. No speculative planned-sequences otherwise.
- **"What it's built with" table**: a technology the plan introduces gets a row in the
  new-module treatment (pale emerald tint, dashed border, a "new" badge); a technology
  the plan drops greys out with a struck name; where only the *usage* changes, the row
  keeps its look and gains the amber `Planned: …` line. The section intro always states
  the stack delta in one sentence — including the honest "the plan adds no new
  technology". Map tech chips get **no** plan styling — the node's border already
  carries its fate.
- Seams-worth-knowing and the key-concept spotlight stay untouched.

## Tone

Written for someone who is not an experienced coder. Nicknames everywhere — Capital
Names in map, cards, prose, and sequence participants; filenames appear only as the
small mono badges. Plain, concrete, short: "Films an animation: steps it forward one
frame at a time, photographs each frame." No hedging, no "essentially", no architecture
jargon ("orchestrates", "abstracts", "middleware") — say what happens instead. Analogies
are welcome when they earn a sentence's work.

## Gotchas (each one cost real debugging time)

- Mermaid `click` lines break with more than one space between node id and `href` —
  single-space only.
- Angle brackets: flowchart node/edge labels are HTML and decode entities **twice** —
  `&lt;name&gt;` becomes `<name>`, which Mermaid then swallows as an unknown HTML tag,
  so `projects/&lt;name&gt;/` silently renders `projects//` (no error box; two accepted
  reports shipped with it). Write Mermaid's own entity codes in flowchart labels:
  `projects/#lt;name#gt;/`. Sequence diagrams are the **opposite**: their text is SVG
  text, `&lt;`/`&gt;` decode once and render fine there, and `#lt;`/`#gt;` corrupts
  wrapped `Note` text (the line-wrapper splits the code mid-entity into garbage like
  `<stampﬂ-` `°gt;`). Rule: `#lt;`/`#gt;` in flowcharts, `&lt;`/`&gt;` in sequence
  diagrams — and eyeball placeholder labels at zoom after rendering, because this
  failure mode is silent.
- Browser-automation tools (Playwright MCP) block `file://` — verify over localhost.
- svg-pan-zoom: strip Mermaid's inline `style` attr, set width/height to 100%, gate
  wheel zoom on Ctrl keydown/keyup, and disable it on window blur (a missed keyup
  otherwise leaves zoom stuck on).
- Mermaid can't measure inside a closed `<details>` — sequence diagrams must
  lazy-render on first expand (the `mermaid-lazy` toggle handler in the scaffold).
- Dark actor boxes need their `tspan` fills set explicitly or the text stays invisible.
- Fullscreen: re-fit svg-pan-zoom on BOTH enter and exit, after a ~100 ms settle.
- PNG export: load the serialized SVG as a `data:` URL, never a blob URL — Chromium
  taints the canvas for blob-URL SVGs containing `foreignObject` (Mermaid's HTML
  labels), and `canvas.toBlob` then throws SecurityError. The `data:` URL variant of
  the same SVG does not taint.

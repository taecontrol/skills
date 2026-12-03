# Filling the template

Copy [page.html](../templates/page.html) next to the main source and replace the demo. Edit only the block between the `CONTENT` and `END OF CONTENT` comments: the three sections in `<main id="page">` and the `PAGE` object. When a page needs something the machinery lacks, change the template, not one page.

## Sections

Keep the three sections in order, with the ids `short`, `fit`, and `how`. Each opens like this, followed by at most one component:

```html
<p class="q">The question this section answers?</p>
<h2>The answer in a few words</h2>
<p class="lead">Two or three sentences.</p>
```

## PAGE

- `title`; `sources`: one line, each source with its status and date, joined by ` · `.
- `lang`: the sources' language. `labels` overrides interface words, keyed as in `L` in the machinery.
- `diagrams`: by name. `label` names the picture for screen readers. `nodes` maps an id to `{name, sub, col, row, kind}`: `sub` lists short lines, and `kind` is `new`, `ext` (outside), or omitted (changed). `edges` lists `{from, to, kind, label}`, `kind` being `a`, `b`, `int` (internal or read), or omitted for ink. `zones` lists `{label, nodes}`. `legend` names each kind used, such as `{a: 'the reminder', new: 'new', plain: 'changed', ext: 'outside'}`.
- `walks`: by name, `{diagram, steps}`; a step is `{title, text, path}`, and `path` lists edges as `'from>to'`.

## Diagrams

Boxes are measured from their text; a column takes its widest box. Edges run at right angles: along a row, down a column, or with one bend in the gap beside the start (`bend: 'end'` uses the gap beside the end). Move a node when an edge would cross a box. `colGap` and `rowGap` give labels room. A diagram sits on a pannable canvas of fixed height, with zoom and reset controls.

## Components

- Diagram `<div data-diagram="name"></div>`; walk `<div class="walk" data-walk="name"></div>`. Both accept `data-height="380"`. A walk reserves its tallest step, so stepping moves nothing.
- Screens: `.shots` of `<figure><img src="<name>-assets/home.png" alt="…" width="390" height="844"><figcaption>…</figcaption></figure>`. Save screenshots in a folder beside the page, named after it, and give each image its pixel width and height so nothing moves when it loads. Add `wide` to `.shots` for screens wider than a phone.
- Cards in a row: `.cards` of `<div class="card"><h4>…</h4><p>…</p></div>`.
- Flow: `.flow` of `<div><b><span class="n">1</span>Title</b>Text</div>`.
- Allowed and denied: `.fork` holding `.fq` (the question), an optional `.hd` row, and rows `<div class="r"><div><span class="yn ok">Sent</span></div><div>When</div><div>Then</div></div>`; `yn no` for denied.
- Before and after: `.ba`, a header row of three `.h` cells, then rows of `.rh`, the before cell, and `.aft`.
- Table: `table.t`.
- Code, only where its shape is the point: `<pre class="code">`, comments in `span.cm`, `<` escaped as `&lt;`.
- Prototype: a plain link, `<a target="_blank" rel="noopener" href="…">Label</a>`. Show product screens as screenshots, never redrawn in boxes.

## Never edit

The `<style>` block, the machinery script, and the header it generates. Colour comes only from the CSS variables: `--a` and `--b` for lines, `--ok` for allowed, `--no` for refused. Never add inline colours.

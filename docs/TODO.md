# TODO: Slide-deck raw-markdown fetch — fixed

**Repository:** ai-for-ee-research
**Date:** 2026-12-02 (originally flagged 2026-12-01)
**Status:** Fixed. Kept here as a record of what broke and how it was resolved.

## What broke

`plugins/copy_slide_sources.py` was an mkdocs `hooks:` entry that copied
`docs/slides/**/*.md` into the build output so the client-side slide
viewer (`docs/slides/slide-viewer.html`) could `fetch()` the raw,
unrendered markdown at runtime. Zensical ignores `hooks:` entirely, so
this copy step never ran under `zensical build --clean` — the builder
this repo's production deploy actually uses — and the raw markdown was
missing from the live site.

**Correction to the original finding:** only the **MicroSims** deck
(`overview-microsims`) actually depends on this fetch-at-runtime
mechanism — its `index.md` embeds `slide-viewer.html?input=...` directly.
The **Static Overview** deck (`overview`) uses a separate, already-static,
pre-rendered `slides.html` (embedded via a plain `<iframe>`), so its own
`slides.md` was never fetched by anything live — the 404 the original
investigation found for `slides/overview/slides.md` was real but
harmless, since nothing in the site actually requests that URL. Confirmed
by grepping the whole repo for both paths before changing anything.

## The fix

Renamed `docs/slides/overview-microsims/slides.md` to `slides.txt` (same
content, non-`.md` extension). Both MkDocs and Zensical treat any `.md`
file under `docs/` as a page to render, discarding the raw text — which
is exactly why a copy hook was needed in the first place. A `.txt` file
isn't rendered by either builder; it's just copied verbatim as a static
asset, so no hook is needed at all. Updated the three places that
hardcoded the old `?input=overview-microsims/slides.md` URL
(`overview-microsims/index.md`'s iframe, fullscreen link, and inline
link) plus the viewer's own doc comments and example text. Removed
`plugins/copy_slide_sources.py` and its `hooks:` entry entirely.

`overview/slides.md` was left untouched (still a real, if unlinked,
MkDocs page — likely the author's own MARP authoring source for
regenerating `slides.html`) since nothing depends on it being fetched
raw.

**Verified live:** `https://dmccreary.github.io/ai-for-ee-research/slides/overview-microsims/slides.txt`
returns 200, and the MicroSims deck loads and pages through correctly at
`https://dmccreary.github.io/ai-for-ee-research/slides/overview-microsims/`.

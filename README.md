# Stlite Extension For Quarto

Embed [stlite](https://github.com/whitphx/stlite) apps (Streamlit running in the browser via Pyodide) in Quarto documents and reveal.js slides, straight from a code block.

This is a fork of [whitphx/quarto-stlite](https://github.com/whitphx/quarto-stlite). It adds on-demand loading of the apps, which keeps memory use down in slide decks with several apps (see [Changes from upstream](#changes-from-upstream)).

## Installing

```bash
quarto add bergam0t/quarto-stlite
```

This will install the extension under the `_extensions` subdirectory.
If you're using version control, you will want to check in this directory.

## Using

Put this in the header of your document, or in the `_quarto.yml` file:

```yaml
filters:
  - bergam0t/stlite
```

Then you can put the code for an stlite (Streamlit) application in a code block marked with `{stlite-python}`.


````markdown
---
title: stlite in Quarto example
format: html
filters:
  - bergam0t/stlite
---

This is an stlite application embedded in a Quarto doc.

```{stlite-python}
import streamlit as st

st.title("Hello Quarto!")
```
````

Each block becomes an iframe that runs the app on [share.stlite.net](https://share.stlite.net). Rendering needs `python` on the `PATH`, which the filter uses to URL-encode the app code.

## FORK - Loading apps on demand

Every app runs its own copy of Pyodide and Streamlit, which takes roughly 150–300 MB of browser memory. So that a deck with many apps doesn't run them all at once, the extension decides when each app is loaded:

| Where | What loads |
|---|---|
| reveal.js slides | Only the apps on or near the current slide. Apps are started a slide early so they are ready when you arrive, and stopped once you have moved on. |
| reveal.js speaker view (`S`) | No apps load in the current/upcoming slide previews. |
| reveal.js print/PDF view or scroll view | All apps. |
| Other HTML formats | All apps, as soon as the page loads. |

In reveal.js, apps are loaded even when they sit inside a fragment that hasn't been revealed yet, so they don't visibly boot when the fragment appears.

### Options

Set these under a top-level `stlite` key, in the document header or `_quarto.yml`. All are optional.

```yaml
stlite:
  lazy: true          # false: load every app as soon as the page loads (the upstream behaviour)
  preload-ahead: 1    # start an app this many slides before its own slide
  keep-behind: 0      # keep an app running for this many slides after its own slide
  max-height: 450px   # cap each app's height; taller apps scroll inside their frame
```

For example, `keep-behind: 1` avoids an app restarting when you step back one slide, at the cost of keeping one more app in memory. `preload-ahead: 0` means at most one slide's apps run at a time, but each app then starts booting only when you reach its slide.

### Capping the height of an app

Each app's frame grows to fit the app. While an app is still loading it can briefly report a much larger height, which can push the rest of a slide out of place, for example when you jump straight to a slide whose app hasn't finished starting. `max-height` stops the frame growing past a set height; an app taller than that scrolls inside its frame.

It takes a positive number of pixels (`450`) or a CSS length (`450px`, `60vh`, `20em`). Percentages aren't accepted, because a percentage height has nothing to measure against in a slide; use `vh` instead. Leave it unset for no cap. Set it for the whole document as above, or for one app on the code block, which overrides the document value:

````markdown
```{.stlite-python max-height="350px"}
import streamlit as st

st.slider("Pick a number", 0, 10)
```
````

Use `max-height="none"` on a block to remove a document-wide cap for that app.

A value the extension can't read is reported as a warning when you render, and ignored: on a block, the app keeps the document's cap; in the header, there is no cap. A pixel cap below 140px (the usual minimum height of an app's frame) lowers that minimum to match.

## Examples

- [example.qmd](example.qmd): a single app in an HTML page.
- [example-revealjs.qmd](example-revealjs.qmd): several apps in a reveal.js deck, to see on-demand loading.

## Changes from upstream

Version 0.3.2 differs from [whitphx/quarto-stlite](https://github.com/whitphx/quarto-stlite) 0.1.0 as follows:

- The iframe URL is written to `data-stlite-src` instead of `src`, and `stlite.js` loads and unloads apps as described above. Upstream loads every app on page load, and in speaker view each preview copy of the deck loads them all again.
- The `stlite` options above.
- iframe-resizer is told the allowed origin (`https://share.stlite.net`) up front, because lazy iframes have no `src` when it is set up.
- The `max-height` option and per-block attribute (0.3.0).
- In reveal.js, the apps on a slide are asked to re-measure their height each time the slide is shown, in case they started while it was hidden (0.3.0).
- App code is read from the pipe to Python as UTF-8, so non-ASCII characters (emoji, £, en dashes) come through intact on Windows, where Python would otherwise use the system codepage (0.3.2).

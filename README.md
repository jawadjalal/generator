# generator

An open-source post generator. Pick a layout, edit the words on the canvas, export a finished image at exact size.

Built for [ambitious](https://useambitious.com) — an AI tutor for UK GCSE students — but the layouts are generic: anything you would want to say in a single square or portrait image can be said here.

## Why

Most "social image" tools give you a template with someone else's taste baked in. This one is a grid, a type scale and eight layouts, in one HTML file. Everything is editable on the canvas, and the export is the exact pixels you see.

## Layouts

| layout | what it says |
| --- | --- |
| statement | one sentence, set large, one rule of colour |
| question | a real exam question with the correct option tinted |
| markscheme | a marked answer with the scheme points ticked |
| number | one figure with one line under it |
| quote | a pull quote, empty until you supply a real one |
| comparison | two columns, honestly compared |
| brand | wordmark, colour swatches, type specimen |
| crop | a photograph with a question card over it |

## Run it

No build step, no dependencies, no network. Serve the folder the files sit in and open it:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

The two Geist weights are in `fonts/` (OFL, licensed for this) and `ads.css` loads them relatively, so any static server works: `npx serve`, `caddy file-server`, or GitHub Pages on the repo root.

## Export

Every layout exports PNG at 1080x1350 and 1600x900, rendered at device pixel ratio 2 so type stays sharp. Download is one click; captions are one click to copy.

The eight layouts exported at 1080x1350 are in `examples/`; the page itself at work, recorded, is `demo/demo.mp4` (with `demo.webm` beside it).

## Files

`index.html` is the page, `app.js` holds the layouts, the editing state and the canvas renderer, `wordmark.js` draws the ambitious wordmark, `ads.css` is the whole stylesheet.

## Add a layout

Layouts are plain objects in the `LAYOUTS` array in `app.js`: an id, a name, a subject colour, a caption, the fields to edit, and a scene function returning positioned elements on a fixed grid. Keep to the rules: one idea per image, two weights, six sizes, no gradients, no emoji, 4.5:1 contrast minimum.

## Licence

MIT. Use it, fork it, ship it.

---

Made by [Jawad](https://jawadjalal.com).

# generous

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

No build step, no dependencies:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Export

Every layout exports PNG at 1080x1350 and 1600x900, rendered at device pixel ratio 2 so type stays sharp. Download is one click; captions are one click to copy.

## Add a layout

Layouts are plain functions returning HTML on a fixed grid. See `layouts/`. Keep to the rules in `DESIGN.md`: one idea per image, two weights, six sizes, no gradients, no emoji, 4.5:1 contrast minimum.

## Licence

MIT. Use it, fork it, ship it.

---

Made by [Jawad](https://jawadjalal.com).

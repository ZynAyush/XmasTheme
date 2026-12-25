# Xmas Theme

Drop-in, vanilla JS Christmas effects for any website. No build step, no
dependencies: two files, a `<script>` tag, done.

Live demo: open `demo/live.html` in a browser. It is self-contained.

Basic integration demo: open `demo/index.html` in a browser; it loads the library files from the project root.

## Features

- **Snow** and **Snowflakes** — two independently toggleable layers of
  falling canvas particles (round flakes vs. unicode snowflake glyphs). Turn
  on one, the other, or both.
- **Snowfall density** — three intensity modes: low, medium, high.
- **Snow on buttons** — any element with class `xmas-snow-btn` collects a
  drift. It is a real row of snow columns: flakes land on it, it slumps to
  its angle of repose, stays lumpy when full, and spills off the ends when
  crowded. Touch the snow itself (not the button) and the touched part
  slumps and slides off; wiping across it clears it. Drawn as an overlay
  that follows the button, so your markup is never touched.
- **Touch screens** — on phones and tablets (no cursor to wipe snow away) the
  pile is limited to a thin dusting that stays on top; anything more slides
  off. A tap on the snow still knocks it off.
- **Real collisions** — shed snow has drag, terminal speed and shared wind.
  Heavy lumps hit other buttons, splash into powder and add to those piles;
  loose snow bounces dully and settles. Mark any other element with
  `xmas-solid` to give snow a ledge to land on.
- **Coloured snow on light pages** — white snow would vanish on a light
  background, so flakes, shed snow and drifts switch to icy blue, lavender
  and aqua tints (with a soft outline) automatically.
- **Snow pile** — falling snow builds a soft pile along the bottom of the
  page. Move the cursor through it to shovel: snow is thrown ahead, lands
  and re-settles, and a berm builds up where you stopped. Snow shed from
  buttons lands on it too. On touch screens it is limited to a thin layer.
- **Hanging garland** — a string of glowing, twinkling bulbs across the top
  of the viewport.
- **Ornaments** — swinging baubles, stars, bells, candy canes and snowflakes
  hanging on threads from the top edge. Hanging length is adjustable: a
  "Ornament Length" control cycles short/medium/long/tall, or set any exact
  scale with `XmasTheme.setOrnamentLength(scale)` (1 = default).
- **Icicles** — a snowy ledge along the top edge with icicles hanging from it.
- **Dark and light pages** — all decorations take their colours from CSS
  variables that switch automatically with the page's look, so they stay
  readable on both.
- Every setting is remembered via `localStorage`.

## Install

Copy `xmas-theme.css` and `xmas-theme.js` into your project, then:

```html
<link rel="stylesheet" href="xmas-theme.css" />
<script src="xmas-theme.js"></script>
<script>
  XmasTheme.init();          // starts whichever features are on (or were saved)
  XmasTheme.mountControls();  // adds the floating toggle panel, optional
</script>
```

Mark any button to collect snow:

```html
<button class="xmas-snow-btn">Buy now</button>
```

## API

```js
XmasTheme.init(options)
// options: { snowDots, snowFlakes, snowDensity, buttonSnow, garland, ornaments, icicles, snowPile }
// snowDensity: "low" | "medium" | "high"

XmasTheme.toggle("snowDots")     // "snowDots" | "snowFlakes" | "buttonSnow" | "garland" | "ornaments" | "icicles" | "snowPile"
XmasTheme.cycleDensity()         // low -> medium -> high -> low
XmasTheme.cycleOrnamentLength()  // short -> medium -> long -> tall -> short
XmasTheme.setOrnamentLength(2.5) // any exact scale; 1 = default length
XmasTheme.isEnabled("garland")
XmasTheme.mountControls(selector) // optional target element, else floats bottom-right
XmasTheme.refreshButtons()        // call after adding new .xmas-snow-btn elements dynamically
```

## Customizing colors

Override the CSS variables in your own stylesheet, loaded after
`xmas-theme.css`:

```css
:root {
  --xmas-snow-color: #ffffff;
  --xmas-garland-green: #1e5f3a;
  --xmas-garland-light: #ffd166;
  --xmas-garland-red: #d64550;
}
```

## License

**All Rights Reserved (ARR).** Copyright (c) 2026 ZynAyush.

No license is granted to use, copy, modify, publish, distribute, sublicense, or sell this project, in whole or in part, without prior written permission from the copyright holder. Viewing or accessing this repository does not grant any additional rights.

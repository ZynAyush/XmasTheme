# XMASTheme

A drop-in Christmas effects library for websites, written in vanilla JavaScript. It has no build step or external dependencies.

## Demo

- **[Open the live demo](https://zynayush.github.io/XmasTheme/)** — try the effects in a running webpage and use the controls to switch them on or off.
- **[Integration example](demo/index.html)** — see how to load the library files into another page.

## Features

- **Snow and snowflakes:** two separate canvas layers. Enable either one or both.
- **Snowfall density:** choose low, medium, or high.
- **Snow on buttons:** add the `xmas-snow-btn` class to an element. Snow collects on the button, settles into uneven piles, and can be knocked or wiped away.
- **Touch support:** on touch screens, button snow stays as a light layer and can be cleared with a tap.
- **Snow collisions:** falling snow has drag, terminal speed, and shared wind. Larger clumps can hit other snow-covered buttons and break into smaller particles. Add `xmas-solid` to an element to give snow a surface to land on.
- **Snow pile:** snow can collect along the bottom of the page. Moving the cursor through it pushes snow forward and builds up a pile. On touch screens, the layer stays thin.
- **Garland:** a string of glowing, blinking bulbs across the top of the page.
- **Ornaments:** hanging decorations that swing from the top edge. The built-in length control cycles through short, medium, long, and tall. You can also set an exact scale with the API.
- **Icicles:** a snowy ledge with icicles along the top edge.
- **Light and dark pages:** decoration colours adapt to the page's appearance.
- **Saved settings:** preferences are stored in `localStorage`.

## Installation

Copy `xmas-theme.css` and `xmas-theme.js` into your project, then add:

```html
<link rel="stylesheet" href="xmas-theme.css" />
<script src="xmas-theme.js"></script>
<script>
  XmasTheme.init();
  XmasTheme.mountControls(); // Optional floating settings panel
</script>
```

To let a button collect snow, add the `xmas-snow-btn` class:

```html
<button class="xmas-snow-btn">Buy now</button>
```

## API

```js
XmasTheme.init(options);

// options:
// {
//   snowDots,
//   snowFlakes,
//   snowDensity,
//   buttonSnow,
//   garland,
//   ornaments,
//   icicles,
//   snowPile
// }

// snowDensity: "low" | "medium" | "high"

XmasTheme.toggle("snowDots");
// Available toggles:
// "snowDots", "snowFlakes", "buttonSnow",
// "garland", "ornaments", "icicles", "snowPile"

XmasTheme.cycleDensity();          // low -> medium -> high -> low
XmasTheme.cycleOrnamentLength();   // short -> medium -> long -> tall -> short
XmasTheme.setOrnamentLength(2.5);  // 1 is the default length
XmasTheme.isEnabled("garland");
XmasTheme.mountControls(selector); // Optional target; defaults to bottom-right
XmasTheme.refreshButtons();        // Call after adding buttons dynamically
```

## Custom colors

Override the CSS variables in a stylesheet loaded after `xmas-theme.css`:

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

No permission is granted to use, copy, modify, publish, distribute, sublicense, or sell this project, in whole or in part, without prior written permission from the copyright holder. Accessing this repository does not grant additional rights.

# FIGGO — Vinyl Street Figures: exact recreation prompt

Build a single-file, full-viewport hero (one `index.html`, inline CSS and vanilla JS, no frameworks, no build step) for a fictional collectible vinyl-toy brand called **FIGGO**. The page is a loud, flat-colour "street" poster: a crowd of eight chunky vinyl designer-toy figures stands on round black display bases in front of a gigantic white italic word (STREET). It works like an editorial fashion lookbook crowd:

- Moving the mouse drifts the crowd like a camera.
- Hovering a figure turns the cursor into a round black VIEW button and updates the bottom bar to that figure's name and items. Nothing else changes on hover.
- Clicking a figure makes every other figure ghost out. The clicked figure stays exactly where it stands and becomes a live 360° turntable video you can drag to rotate.
- At the same moment a colour circle floods the screen from that figure, the giant word swaps letter by letter to the figure's series word, and a white paper receipt drops in from the top right.
- A vertical FIGURES / SETS pill re-arranges the crowd into a staggered grid.

Everything must match the values below exactly. All characters and brands are fictional.

---

## 1. Assets (use these exact URLs)

All images are transparent full-frame cut-outs, 3200×1800 webp served through the Higgsfield image proxy. Every figure file is a full 16:9 frame in which only that one figure is opaque, standing exactly where it stands in the composition. Each file is shown as a CSS background on a small box that crops its own figure (see section 4). The design coordinate space is **1600 × 900**, so every background is drawn at `background-size: 1600px 900px` inside the 1600×900 stage.

| id | Name on base | Series word | Flood colour | Cut-out URL (background-image) |
|---|---|---|---|---|
| bubble | BUBBLE | CANDY | `#F2479B` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105459_52545da7-25ed-4ef9-a3fb-e9faa703e0d5.3c4beaf50ecbdbaa1c04832aed5e77545e763d8d8f98b891133b1121738da3b7.png&w=3200&q=85 |
| kai | KAI | STREET | `#F03700` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105500_98e01df8-d424-4286-8de9-d8870addc217.7ea95989b33ee5f0def8ece66394ca22632c6e34d513be02097d2a661b69a5d6.png&w=3200&q=85 |
| volt | VOLT | WIRED | `#4FB81C` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105455_9095733c-d909-424c-865b-de178b5dfd3b.0dd9855ed932594729c049839446a10ddba3e68247d660044bc16ae8c593b1cf.png&w=3200&q=85 |
| pixel | PIXEL | GLITCH | `#7A35E0` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105503_3fcda68c-c1e3-45ae-aa46-4f8cce8b5ad4.01522dc8ce8e38fde9f917e9af6fbeb76e18a84d315dec32b21151b9279f6c43.png&w=3200&q=85 |
| rin | RIN | RAIN | `#6E8A2C` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105500_d5a93579-1f36-422c-9b22-cdcf28a15f55.730dd42ae8b87f170d7b7f9684a80a1c473261573720da31184bb96c48fde4ba.png&w=3200&q=85 |
| orbit | ORBIT | ORBIT | `#1F64E0` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105455_63fc8712-5cad-428b-80ea-bbd106535d89.e1b6a4847c4ad019dd1b6492727956b0a1318736f831b7a22e547298fbd7ebf2.png&w=3200&q=85 |
| oni | ONI | SPIRIT | `#D61F2C` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105502_31c72211-e232-403b-9bd2-1f232903570d.92caa445d2e165a3d401d7c8c91400c21c6f54a3047ea3527dc82c04eb32a2b8.png&w=3200&q=85 |
| drip | DRIP | SUNNY | `#F2A900` | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105615_a3dd4095-5167-43dd-825e-786c64cd4c6e.3aa0610c6d840667f645be06310b8fd2775081fa1ad6724446392eec3cac962e.png&w=3200&q=85 |

**Far crowd layer.** A row of small, softly blurred distant figures behind the eight main ones. It is a full-stage background (`background-size:1600px 900px`, no repeat):
https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261210_105650_f227b128-70c8-4220-889a-e95a530c9591.219671691a7610e6154131c8b50fa9a5788f81f5821f20c29d470163a068b94e.png&w=3200&q=85

**Turntable videos.** Each is 2206×946, 25 fps, 10.0 s, H.264 with a single keyframe and no audio. Each shows four of the figures side by side, each turning exactly one full 360° in sync and ending where it started, so the clip loops seamlessly. The figures stand on flat chroma backgrounds.

- **g1**: BUBBLE, KAI, PIXEL, ONI, left to right, on chroma **green**.
  https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261210_113606_23be2f95-3130-4f2e-ba84-21d610cf8952.mp4
- **g2**: VOLT, RIN, ORBIT, DRIP, left to right, on chroma **magenta**. Magenta is used because VOLT and RIN wear green.
  https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261210_113151_7ee811ce-1673-47d8-97b5-b6120e23307d.mp4

The CDN sends `Access-Control-Allow-Origin: *`, so load the videos with `crossOrigin="anonymous"`, `muted`, `loop`, `playsInline` and `preload="auto"`. Upload them to WebGL directly.

**Fonts (Google Fonts).** `https://fonts.googleapis.com/css2?family=Archivo:ital,wdth,wght@1,62..125,900&family=Barlow+Condensed:ital,wght@0,600;0,700;0,800;1,800;1,900&display=swap`

- **Archivo** Italic 900, variable width 62–125%: only the giant series word.
- **Barlow Condensed** 600/700/800 upright and 800/900 italic: every other piece of text.
- Fallbacks: `"Arial Black",sans-serif` for the word and `"Arial Narrow",sans-serif` for UI.

---

## 2. Canvas, colour and scaling

- `html, body`: full height, `overflow:hidden`, background `var(--bg)`, white text, Barlow Condensed, antialiased. `--bg` starts as **#F03700**, KAI's STREET red.
- **#flood**: a fixed full-screen layer at z-index 0 that holds the colour circles (see section 6).
- **#stage**: a fixed 1600×900 box at z-index 1, with `left:50%; top:50%; transform-origin:0 0`.
  - On desktop it is scaled by `u = min(innerWidth/1600, innerHeight/900) × 0.995` and positioned with `translate(-800u px, -450u px) scale(u)`, so the design is centred and contained.
  - Everything inside the stage uses 1600×900 design pixels.
- **UI scale `--n`**: the UI chrome sits outside the stage, fixed to the viewport edges, and is sized with `--n = clamp(0.62px, min(w/1600, h/900), 1.25px)`. Every UI size below is written as "N px" and means `calc(var(--n) * N)`.
- **Phone (≤760 px wide)**:
  - `u = min(w/720, (h−250)/520)`.
  - The stage is centred on the active figure's centre x, clamped to 440…1160, with design centre y 470 and a +20 px vertical nudge. It animates with `transition: transform .8s cubic-bezier(.6,0,.2,1)`, so swiping pans the crowd to the next figure.
  - The word box is re-laid to the visible width.

---

## 3. The giant word (#word)

- **Placement**: absolute inside the stage, full width with 40 px side padding, top 62 design px, height 260. Flex-centred, overflow hidden, `pointer-events:none`, `will-change:transform`.
- **Text box `.w`**: absolutely centred (`translate:-50% -50%`) and skewed with `transform: skewX(-9deg)` on top of the true italic.
  - Archivo 900 italic, letter-spacing −0.02em, line-height 1, white, no wrap.
  - Each letter is its own inline-block `<span>` with `transition: transform .7s cubic-bezier(.7,0,.2,1)` and `will-change: transform`.
- **Fitting**: every word has the same cap height as STREET in the design, which spans x≈120–1500 with its cap line at y≈65–310.
  - Font size is fixed at **422 design px**.
  - Binary-search `font-stretch` between 62% and 125% (9 iterations) so the word's width is ≤ 1380 design px. On phone the limit is 90% of the visible stage width, with font size `min(422, max × 0.3)`.
  - If the result is still narrower than 80% of the limit, grow the font size up to ×1.12.
  - Cache the result per word, and pre-measure all eight words once `document.fonts.ready` resolves so a swap never measures layout.
- **Swap animation** (direction `dir` = +1 when the new figure's index is higher, −1 otherwise):
  - The old letters slide to `translateY(-dir × 105%)`, each delayed `k × 0.03 s`, and are removed after 900 ms.
  - A new `.w` is created with letters at `translateY(dir × 105%)`. Two frames later they slide to 0, each delayed `0.05 + k × 0.035 s`.
  - The word box clips the letters, so they roll in and out like a split-flap display.
  - The swap starts 140 ms after the click, so it follows the colour flood instead of landing on the same frame.

---

## 4. The crowd

Eight figure boxes `.fig`, absolutely positioned in design px. Each box crops its own cut-out: an inner `.im` element fills the box with the figure URL as its background, `background-size:1600px 900px` and `background-position: −x px −y px`. Z-index is `10 + round(bottom)`, so lower figures sit in front.

| idx | id | x | y | w | h | bottom (z) |
|---|---|---|---|---|---|---|
| 01 | bubble | 59.1 | 290.0 | 196.2 | 305.3 | 595.3 |
| 02 | kai | 550.9 | 260.0 | 318.8 | 469.1 | 729.1 |
| 03 | volt | 220.0 | 337.6 | 240.3 | 340.0 | 677.6 |
| 04 | pixel | 422.6 | 284.4 | 177.1 | 267.9 | 552.4 |
| 05 | rin | 882.4 | 296.8 | 170.6 | 298.5 | 595.3 |
| 06 | orbit | 1067.4 | 284.1 | 139.4 | 245.9 | 530.0 |
| 07 | oni | 1198.8 | 337.9 | 188.5 | 335.3 | 673.2 |
| 08 | drip | 1370.0 | 284.4 | 144.4 | 255.9 | 540.3 |

- **KAI**, the orange-cap skater holding a lightning-bolt skateboard, is the big front-centre hero.
- **Left side**: BUBBLE (pink bubblegum girl with goggles), VOLT (lime hoodie and headphones) and PIXEL (purple hood with glowing pixel X-eyes).
- **Right side**: RIN (olive frog-hat girl with a frog plush), ORBIT (blue astronaut puffer), ONI (red oni-mask hoodie) and DRIP (yellow raincoat).

Each figure's printed name sits on its black base inside the artwork.

**Hit area.** Each `.fig` has an invisible `.hit` child inset `6% 12% 0 12%` with a rounded `40% 40% 30% 30%` radius. Only `.hit` takes pointer events.

**Far layer.** `#far` sits inside the stage behind the figures, full stage, with `will-change:transform` and `transition: opacity .5s`.

**Camera drift (parallax)**, run every rAF:

- Smooth the pointer: `px += (tx − px) × 0.07`, where `tx = clientX/innerWidth − 0.5`, and likewise `py`.
- In crowd mode with nothing open:
  - each figure gets `translate: (−px × 70 × d) px, (−py × 14 × d) px` with depth `d = (bottom − 430)/400 + 0.6`, so front figures move more;
  - the far layer moves `−px × 18, −py × 4`;
  - the word moves `−px × 26, −py × 6`.
- Every `.fig` has `will-change: transform` and `transition: opacity .45s, transform .9s cubic-bezier(.7,0,.15,1)`.

**Intro.** The body starts with class `pre`: figures at `opacity:0; transform: translateY(80px)`, letters at `translateY(110%)`, UI at `opacity 0`. Preload all nine images (`new Image().decode()`), then remove `pre`:

- each figure rises in with a transition delay of `0.15 + |centreX − 800|/1600` seconds, so the middle rises first;
- the UI fades in over 0.8 s after a 0.4 s delay;
- the delays are cleared 1.4 s later.

---

## 5. Hover: VIEW cursor and bottom bar only

The reference behaviour is a fashion crowd: hovering never changes the colour or the word.

- **Pointer enters a `.hit`** (mouse only): add `body.hovering` and set the cursor to `none` over the hit.
- **VIEW cursor `#pill`**:
  - A fixed 72 px black circle (#111) with white Barlow Condensed 800 "VIEW", 15 px, letter-spacing .08em, centred on the pointer: `left/top −36px`, moved with `transform: translate(clientX, clientY)` on every `pointermove`.
  - It scales from 0.3 to 1 with `transition: scale .35s cubic-bezier(.3,1.6,.5,1), opacity .2s`.
  - It is visible only while hovering and nothing is open.
- **Bottom bar**: it switches to the hovered figure with the rolling animation below.
- **Prefetch**: 850 ms after a hover, inside `requestIdleCallback`, call `load()` on that figure's turntable video, so opening it is instant.
- **Pointer leaves**: `body.hovering` is removed after 60 ms. The bar keeps the last hovered figure.

---

## 6. Click: ghost the crowd, flood, word, turntable, receipt

Clicking a figure's `.hit`, pressing Enter or clicking the "···" button opens that figure. In this order:

1. **Flood.** A new `<i>` is appended to `#flood`. It is a 320 px circle (`border-radius:50%`, background = figure colour, `will-change:transform`) centred on the figure's centre (box centre x, 45% down).
   - Animate it with WAAPI from `scale(0)` to `scale((2R+40)/320)`, where R is the distance from that point to the farthest viewport corner.
   - Duration 750 ms, easing `cubic-bezier(.6,0,.2,1)`, `fill:forwards`.
   - On finish, set `--bg` to the colour and remove the older circles.
   - Scaling a small circle with a transform keeps the effect compositor-only. Don't animate `clip-path` on a full-screen layer.
2. **Word.** After 140 ms the word swaps to the figure's series word (section 3).
3. **Ghosting.** `body.focus` is set. Every other figure goes to `opacity:0; pointer-events:none` over 0.45 s and the far crowd fades to 0. No blur filters (they are too expensive).
   - The chosen figure keeps its exact place and size, like the reference: no zoom, no move.
   - The camera drift pauses.
4. **Turntable** (section 7). It swaps in on the first decoded video frame. The still `.im` gets `visibility:hidden` once the video is live (class `spin`).
5. **Receipt.** `#rc` slides down from `translateY(-110%)` to `translateY(70 px)` with `transition: transform .8s cubic-bezier(.7,0,.15,1)` after a 0.32 s delay.
6. **Hint.** A black pill reading "DRAG TO ROTATE · 360°" appears centred 12 px under the figure's box, clamped to the viewport.
   - 40 px high, 18 px side padding, Barlow Condensed 800, 15 px, letter-spacing .08em.
   - It has a small 22 px elliptical-arrow icon drawn as an SVG stroke: `M3 12a9 4 0 0 0 18 0M21 12l-3-2M21 12l-2 3`.
   - It fades and rises 14 px into place over .45 s after a .5 s delay, and hides while dragging.
7. **Close button `#x`.** A 46 px white circle with a black × (two 2.6-stroke lines), fixed at right 440 px, top 80 px. It pops in from `scale(.5) rotate(-90deg)` with `cubic-bezier(.3,1.5,.5,1)`.

**Closing.** Escape, the × button or a click anywhere outside the figure, receipt and UI closes it:

- the turntable stops;
- the receipt rises;
- the crowd and far layer fade back;
- the colour and word stay on the last opened figure.

**Arrows.** ArrowLeft / ArrowRight step through the figures in index order. While open, the next figure opens in place (new flood, word and turntable). When closed, they only move the bottom bar.

**Phone.** Swiping left or right more than 50 px does the same and re-pans the stage.

---

## 7. 360° turntable: keyed video, cropped per figure, drag to scrub

Each figure is one quarter of its group video. Per figure, using 2206×946 video pixels:

| id | video | quarter x0 | quarter width | canvas left | top | width | height (as fractions of the .fig box) |
|---|---|---|---|---|---|---|---|
| bubble | g1 green | 0 | 552 | −0.1645 | −0.2461 | 1.2869 | 1.4174 |
| kai | g1 green | 552 | 551 | −0.1114 | −0.2436 | 1.2118 | 1.4139 |
| pixel | g1 green | 1103 | 551 | −0.1002 | −0.2211 | 1.2204 | 1.3851 |
| oni | g1 green | 1654 | 552 | −0.1366 | −0.1819 | 1.3890 | 1.3383 |
| volt | g2 magenta | 0 | 552 | −0.0384 | −0.1587 | 1.0652 | 1.2902 |
| rin | g2 magenta | 552 | 551 | −0.1255 | −0.1349 | 1.2859 | 1.2618 |
| orbit | g2 magenta | 1103 | 551 | −0.1062 | −0.1290 | 1.2897 | 1.2553 |
| drip | g2 magenta | 1654 | 552 | −0.0994 | −0.1236 | 1.2925 | 1.2499 |

These fractions place the whole quarter so that frame 0's figure lines up with the still cut-out: same base line, same centre, same height. Absolutely position the canvas inside the figure's `.b` wrapper with left/top/width/height in %.

**WebGL keying.** Use a canvas sized quarterWidth × 946 with `premultipliedAlpha:true`, `alpha:true` and `preserveDrawingBuffer:true`, and a full-screen triangle strip.

- Sample the video at `uv.x × (quarterWidth/2206) + x0/2206`.
- **Green**: `d = g − max(r,b)`, `alpha = 1 − smoothstep(.10, .30, d)`, spill `g = min(g, max(r,b) × .96)`.
- **Magenta**: `d = min(r,b) − g`, same alpha, spill `r −= max(d,0) × .9; b −= max(d,0) × .9`.
- Output premultiplied `vec4(c × a, a)`.
- Re-upload the video frame with `texImage2D` on every `requestVideoFrameCallback`.

**Fallback without WebGL** (some Chrome GPU-blocklisted states): draw the quarter into a 2D canvas with `willReadFrequently`, run the same key per pixel in JS (alpha ramp 25…77 on the 0–255 scale, then a smoothstep shape) and `putImageData`.

**Playback.** On open, set `currentTime = 0` (the only keyframe, so the seek is instant and frame 0 matches the still) and play. One loop of 10 s is one full turn, so the idle spin is simply the video playing.

**Frame cache for scrubbing.** These videos have a single keyframe, so seeking is slow. Instead:

- while the video plays, `createImageBitmap(canvas)` the keyed output into 72 slots, where `slot = floor(mediaTime/duration × 72)`;
- on `pointerdown` (once any slot exists):
  - pause the video;
  - show a second 2D canvas at the same rect and hide the GL canvas;
  - drag: `pos = startPos − dx / canvasWidth × 72 × 0.8`;
  - draw the nearest cached slot, then cross-fade the next slot on top with alpha = the fractional part, so the motion stays smooth between cached angles;
- on release, coast with velocity × 0.93 per frame, then seek the video to `pos/72 × duration`. On `seeked`, play again and swap back to the GL canvas on its next frame.
- The cursor is `grab`, and `grabbing` while dragging.

---

## 8. UI chrome (fixed, z-index 5, white unless noted)

- **Top bar**: height 60, side padding 30.
  - **Left**: the live clock ("10:59 AM" style, `toLocaleTimeString('en-US', {hour:'numeric', minute:'2-digit'})`, refreshed every 15 s), then a 20×12 three-slash signal glyph, then "COLLECTIBLES". Barlow Condensed 700, 17 px, letter-spacing .02em, gap 16.
  - **Centre**: the logo "FIGGO" in Barlow Condensed 900 italic, 40 px, letter-spacing −.01em, with a small upright "®" at .35em raised .95em.
  - **Right**: a battery glyph (28×14 white-outlined rounded rectangle with a 3×5 nub) and "100%". Then "BAG (0)": a 38-high pill with a 2 px white border and 30 px side padding, 700 weight, 17 px. When the count changes it pops (scale 1.15 with inverted colours at 40%, over .5 s).
- **QR**: a 63 px white square at left 30, top 68, with 3 px padding, holding a generated 25×25 QR-style SVG with three finder squares.
- **View toggle**: a vertical white pill on the right edge (right 30, vertically centred and nudged up 60%), 42×156, radius 999, soft shadow.
  - Two rotated labels, "FIGURES" (top) and "SETS", in 800 weight, 14 px, letter-spacing .06em.
  - A black knob behind the active half slides over .45 s with `cubic-bezier(.6,0,.2,1)`. The active label turns white.
- **Bottom bar**: height 170, padding 0 30 28, items aligned to the bottom.
  - **Index (330 wide)**:
    - The counter "02 / 08" in 700 weight, 19 px.
    - A 32 px outlined circle button "···" that opens the figure; it inverts on hover.
    - Under them, the figure name in a 86-high mask: 900 italic, 92 px, line-height .95. Names roll in and out vertically (110%) over .6 s with `cubic-bezier(.7,0,.2,1)`.
  - **Chips**: three white pills, centred, gap 22. Each is 250×78, fully rounded, with 6 px padding and `box-shadow 0 4px 18px #0001`.
    - Each has a 66 px round thumbnail. It is a background crop of the same figure cut-out URL, zoomed to the item: centre at the item's (hx, hy) of the figure box, radius r × figure width.
    - Then two lines: the item name (800, 21 px) and the price (700, 21 px), in #111.
    - On a figure change the chips drop 130 px and fade, swap after 180 ms, then rise back staggered .05 s, with `cubic-bezier(.3,1.4,.5,1)`. They lift 4 px on hover.
    - Clicking a chip adds that item to the bag.
  - **SHOP THIS** (right): 900 italic, 50 px, then an 86 px black circle with a white + (2.6 stroke) that rotates 90° and scales to 1.06 on hover. It adds the figure to the bag.
- **Adding to the bag**: a 60 px copy of the chip thumbnail flies to the BAG pill in a 0.8 s arc, `cubic-bezier(.5,0,.3,1)`: rising 60 px at 60% of the way, then shrinking to .15 at 40% opacity. The count then increments and the pill pops.

**Items per figure** (name, price, thumbnail centre hx/hy, radius r as a fraction of figure width):

| Figure | Item 1 | Item 2 | Item 3 |
|---|---|---|---|
| BUBBLE | BUBBLE FIGURE $58 (.50, .28, .20) | PINK BOMBER $88 (.76, .52, .15) | CLOUD SNEAKERS $64 (.74, .83, .13) |
| KAI | KAI FIGURE $58 (.52, .30, .20) | MINI DECK $24 (.15, .72, .15) | ORANGE CAP $36 (.60, .10, .20) |
| VOLT | VOLT FIGURE $58 (.50, .30, .20) | LIME HOODIE $72 (.66, .50, .15) | BOLT SNEAKERS $64 (.70, .82, .13) |
| PIXEL | PIXEL FIGURE $58 (.50, .30, .22) | GLITCH HOODIE $78 (.64, .52, .15) | VOID KICKS $64 (.58, .86, .14) |
| RIN | RIN FIGURE $58 (.46, .30, .20) | FROG PLUSH $29 (.86, .50, .13) | RAIN PARKA $84 (.42, .62, .15) |
| ORBIT | ORBIT FIGURE $58 (.50, .30, .22) | ORBIT PUFFER $96 (.42, .56, .15) | MOON BOOTS $68 (.62, .85, .13) |
| ONI | ONI FIGURE $58 (.48, .27, .21) | RED HOODIE $72 (.76, .50, .15) | WAR KICKS $64 (.76, .86, .13) |
| DRIP | DRIP FIGURE $58 (.50, .30, .20) | RAIN SLICKER $74 (.60, .55, .15) | YELLOW BOOTS $54 (.62, .86, .13) |

---

## 9. Receipt (#rc)

- **Card**: fixed white paper, right 90, top 0, width 330, padding 22/24/26, #111 text, Barlow Condensed. `box-shadow 0 12px 24px #0002`, `will-change:transform`, `contain: layout paint`.
- **Torn bottom edge**: a 10 px zig-zag strip in a `::after`, built from two 45° linear gradients 10 px wide.
- **Contents, top to bottom**:
  - "FIGGO®" in 900 italic, 40 px, centred.
  - The meta line "DROP 02 · STREET SERIES · VINYL" (index and series word of the open figure), 600 weight, 12 px, letter-spacing .08em, #444.
  - A dashed top rule (1 px dashed #999), then an ordered list of the three items. Each row is a grid of 26 px / 1fr / auto: a grey "01" number, the name and the price, 700 weight, 16 px, with 1 px dashed #ccc separators.
  - "SUBTOTAL" and "WHOLE DROP −10%" lines (13 px, #555), then "TOTAL" with the discounted total ($ with 2 decimals) at 34 px.
  - A full-width 42 px black button, "ADD WHOLE DROP TO BAG →" (800, 14 px, letter-spacing .08em). It turns to the flood colour on hover and adds all three items.
  - A 44 px barcode from a repeating linear gradient of 1–3 px black bars.
  - "THANK YOU FOR COLLECTING FIGGO." in 11 px, 700 weight, letter-spacing .1em.

---

## 10. SETS (grid) mode

Clicking SETS closes any open figure, hides the word and the far layer (opacity 0), and stops the drift.

- The figures move with their 0.9 s transform transition into a loose, staggered 4×2 grid (2×4 on phone), like the reference camera pulling back:
  - the grid area is 1360×640 starting at y = 150 (phone 880×1100 at y = −60);
  - each figure is scaled to `min(cellH × .66 / h, cellW × .7 / w)`, standing on a baseline at 82% of its cell;
  - per-slot jitter of x [0,−40,30,−20,25,−35,40,−15] and y [0,30,−18,24,−26,10,−30,20] in design px (none on phone).
- Under each figure a label reads "01. CANDY · $58" (700, 20 px).
- Hover and click work exactly as in the crowd; clicking switches back to FIGURES and opens the figure.

---

## 11. Accessibility, motion and performance

- Figures are `role="img"` with aria-labels ("KAI vinyl figure"). Buttons have labels, the toggle is an `aria-pressed` group, and the receipt is an `<aside>`.
- `prefers-reduced-motion` cuts every transition to .01 s and stops the animations.
- **Performance budget** (120 Hz displays):
  - no CSS filters on large layers;
  - the flood is a transform on a small circle;
  - word fits are cached;
  - the receipt and letters are pre-promoted layers;
  - videos are prefetched on hover;
  - the GL keying runs only on new video frames.
  - Idle, hover and spin should hold 120 fps.

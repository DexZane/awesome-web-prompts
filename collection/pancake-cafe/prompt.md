# STACKS — pinned scroll-story pancake hero: exact recreation brief

Build a single-page, single-section landing hero for a fictional pancake café called STACKS. The whole page is one pinned scroll story: the visitor scrolls through eight beats while a sticky full-screen stage stays in place. A young woman sits cross-legged on a giant two-pancake stack; on scroll she lifts off and floats out of the top of the screen while the camera turns to a front view; the visitor then picks a syrup and the stack "dyes" itself with an organic spreading blob; scrolling on drops a third pancake onto the stack; finally the woman drops back in and sits on the taller stack: "TOLD YOU. HARD TO SAY NO TO." Everything that moves inside the scene (the woman, the camera, the falling pancake) comes from three AI video clips that are scrubbed frame by frame by the scroll position. Code only draws those frames to a canvas, runs the dye mask, and animates the UI text.

Write it as one HTML file with inline CSS and inline JavaScript, no frameworks, no build step.

---

## 1. Media (use these exact URLs)

All images are served through the images.higgs.ai resizer at 1920 px wide, WebP, quality 85. All clips are 1920×1080, 25 fps, H.264 MP4, served with `Access-Control-Allow-Origin: *` (CORS is required because frames are copied into canvases). Load every image and video with `crossOrigin = "anonymous"`.

| Key | What it shows | URL |
|---|---|---|
| hero | Hero plate: the woman (long wavy brown hair worn open, butter-yellow cardigan over a white collared blouse, long blue denim skirt, white socks, red Mary-Jane shoes) sitting cross-legged on top of two thick golden pancakes with honey drips and a pat of butter, on a cream plate, 3/4 high studio angle, flat cream background. This is also the first frame of clip 1. | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261201_064826_180e5be9-7b69-4397-b0bd-d42953e9bc8b.png&w=1920&q=85 |
| honey | Straight front view of the empty two-pancake stack with honey (end frame of clip 1, start of clip 2; also the honey dye state). | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261201_064900_a814f648-5361-4144-8702-5565b0a058fe.png&w=1920&q=85 |
| vanilla | Same front view, pixel-aligned with "honey": pale ivory pancakes with a thick vanilla cream glaze. | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261201_064938_9e351d09-258e-4b7c-bfef-c8ab63ce88c9.png&w=1920&q=85 |
| straw | Same front view, aligned: soft pink strawberry pancakes with pink strawberry syrup. | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261201_064942_0eb4000d-6ed7-41c4-87c4-7c9a757fc0c6.png&w=1920&q=85 |
| cocoa | Same front view, aligned: cocoa-brown pancakes with dark maple-chocolate syrup. | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261201_064946_f0d3ce72-1fae-423a-8000-889dd3cceae5.png&w=1920&q=85 |
| three | Front view of the three-pancake stack with honey (fallback for the "one more" beat). | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261201_064950_55427a9a-006f-4ddd-a99f-02659141874a.png&w=1920&q=85 |
| seated | The woman sitting front-facing on the three-pancake stack, legs hanging over the front, ankles crossed, hands planted on either side (fallback for the final beat). | https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261201_065031_edb169b4-37d5-4e4e-bb5f-94a23adad1b4.png&w=1920&q=85 |
| clip 1 (float up) | 4.24 s, 106 frames. She lifts straight off the stack still cross-legged, her legs uncross and straighten as she rises, and she floats out through the top edge while the camera orbits from the 3/4 view to the straight front view. Use frames 0–105. | https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261201_071946_40ed96f8-fbe7-46a9-96bd-b30b1275eb54.mp4 |
| clip 2 (grow) | 4.24 s. A third pancake drops from above onto the two-stack, squashes and settles (settled by frame 72; the rest is static). Use frames 0–72. | https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261201_065031_63806a5c-4d8e-455c-b359-1b564cb85bdd.mp4 |
| clip 3 (return) | 4.24 s. The woman drops in from the top and lands sitting on the three-stack, bounces once and settles (settled by frame 70). Use frames 0–70. | https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20261201_065112_8bec2082-ad59-4ac7-9821-9ae353a54f5c.mp4 |

Every frame and still shares the same 1920×1080 frame space; all scene coordinates below are in that space.

## 2. Fonts

Two Google fonts, latin subset, `font-display: swap`:

- **Anton** 400 (ultra-condensed heavy grotesk) for the wordmark, all giant uppercase headlines, prices and the cart title. WOFF2: https://fonts.gstatic.com/s/anton/v27/1Ptgg87LROyAm3Kz-C8.woff2
- **DM Sans** variable, weights 100–1000 (one file), for everything else. WOFF2: https://fonts.gstatic.com/s/dmsans/v17/rP2Yp2ywxg089UriI5-g4vlH9VoD8Cmcqbu0-K4.woff2

(Equivalent: `https://fonts.googleapis.com/css2?family=Anton&family=DM+Sans:wght@400;500;600;700&display=swap`.)

## 3. Colour tokens and head

Title: "STACKS · Buttermilk pancakes". Viewport meta `width=device-width,initial-scale=1`.

| Token | Value | Use |
|---|---|---|
| --bg | #FAF2D8 | Page and stage colour; it is sampled from the clips' own flat background so the canvas edges disappear |
| --head | #B8501A | Toasted orange: wordmark, headlines, prices, buttons, badge, hotspots, cart count |
| --ink | #3F2E12 | Body text, nav text, swatch ring |
| --muted | #8A7A5C | Eyebrows, price sub-lines, cart variant lines |
| --paper | #FFFBEF | Cart drawer and hotspot pill background |
| --ease | cubic-bezier(.25,.75,.2,1) | Soft glide for all UI moves |
| canvas BG | #FAF2D8 / rgba(250,242,216,·) | Canvas fill, feathering and dimming |

Reset: `* { box-sizing: border-box; margin: 0; padding: 0 }`. Body: background --bg, colour --ink, DM Sans, antialiased, `overflow-x: hidden`. Buttons: inherit font and colour, no background or border, pointer cursor.

## 4. Scaling system

One design unit `--u = min(100vw / 1440, 100vh / 900)` (the layout is drawn on a 1440×900 frame). Below 820 px wide, or whenever the viewport is portrait (`max-aspect-ratio: 1/1`), `--u = 100vw / 430` and the small-screen overrides in section 8 apply.

## 5. Structure (DOM order)

- `section#story`: `position: relative; height: (TOTAL + 1) × 100vh`, where TOTAL = 11.35 screens (set from JS as the CSS variable `--screens = 12.35`).
  - `div#stage`: `position: sticky; top: 0; height: 100vh; width: 100%; overflow: hidden`.
    - `canvas#scene`: absolute, fills the stage, `display: block`, aria-hidden. Drawn at devicePixelRatio (capped at 2).
    - `header.nav`: absolute top, z-index 20, flex space-between, padding 22u top/bottom × 40u left/right.
      - Wordmark link "STACKS": Anton 34u, letter-spacing .01em, colour --head, line-height 1, href "./".
      - Cart button "CART" + count badge: DM Sans 600, 17u, letter-spacing .08em, gap 10u. The badge is a 28u-tall pill (min-width 28u, radius 99px) in --head with white 14u/600 text, starting at 0. On every add it scales to 1.25 for 300 ms (transition .45s --ease).
      - The navbar has only these two items (no centre links).
    - Four beat layers (`.beat`, absolute, inset 0, z-index 10, `pointer-events: none` unless `.on`). Each animated child has class `.fx`: hidden state is opacity 0 + translateY(14u); `.on` state is opacity 1 + no transform; transitions are opacity .3s ease-out and transform .5s --ease, with stagger classes d1/d2/d3 adding 0.05/0.10/0.15 s delay when turning on. See section 6.
  - After the story: `div.veil` (cart overlay) and `aside.drawer` (cart).

### Shared text styles

- `.eyebrow`: DM Sans 600, 15u, letter-spacing .14em, uppercase, --muted.
- `.copy`: DM Sans 400, 17.5u, line-height 1.32, --ink.
- `.big`: Anton 400, uppercase, --head, line-height .93, letter-spacing .005em.

### Beat 0 — hero (`data-beat="hero"`, on at load)

- `.hero-top`: absolute, centred horizontally (left 50%, translateX(-50%)), top 50u, width 560u, centred text.
  - Eyebrow: "STACKS · BUTTERMILK PANCAKES".
  - Copy (margin-top 12u, d1): "Two thick buttermilk rounds, slow-cooked on cast iron. Pour on the honey, sit back, stay a while."
- `h1.big.hero-head` (aria-label "Hard to say no to."): absolute, left/right 0, bottom 22u, centred, font-size 112u. Two masked lines, "HARD TO" and "SAY NO TO.". Each line is a block with `overflow: hidden`, line-height 1.08, padding-top .02em, margin-bottom −.12em; its inner span starts at translateY(105%) and rises to 0 over 1 s with --ease when the html element gets class `loaded` (line 2 delayed 0.08 s). When the hero beat turns off, the spans drop back to 105% in 0.45 s with no delay (and rise again on scroll-back).
- Scroll badge (button, aria-label "Scroll down", d2): absolute left 40u, bottom 36u, 128u square, grid-centred. An SVG (viewBox 0 0 120 120) with text on a circle path of radius 47 centred at 60,60: "ONE MORE BITE · SCROLL · ONE MORE BITE · SCROLL ·" in DM Sans 700, 10.6px, letter-spacing .16em, fill --ink, rotating 360° every 14 s linear, infinite. In the middle a 56u circle in --head holding a white down-arrow (stroke 2.2, round caps: a vertical line from 12,5 to 12,19 and a chevron 6,13 → 12,19 → 18,13 in a 24 viewBox, drawn at 44% size). On hover the circle scales to 1.08 (.5s --ease). Clicking smooth-scrolls to the start of the "turn" beat.

### Beat 2 — "YOUR TURN." (`data-beat="turn"`)

- `h2.big.title`: "YOUR TURN.". The `.title` style is absolute, left/right 0, bottom 26u, centred, font-size 112u.

### Beat 3 — the double (`data-beat="two"`)

- `.beat-top` (absolute, centred, top 72u, width 520u): eyebrow "STACKS · THE DOUBLE"; copy (d1) "Two buttermilk rounds, butter on top. Pick a syrup and watch it soak right through."
- `.price` (d1): absolute right 40u, top 84u, right-aligned. Number "€12.90" in Anton 46u --head, line-height 1; sub-line "PER STACK · SERVES ONE" in DM Sans 13u --muted, margin-top 6u, letter-spacing .04em.
- `.swatches` (d2, role group, label "Syrup"): absolute left 40u, vertically centred, column, gap 14u. Four 30u round buttons with these fills and labels: #F2C13F Honey (pressed at start), #E9D9C6 Vanilla cream, #F4ACBB Strawberry, #8D5433 Cocoa maple. Hover scales to 1.12 (.45s --ease). The pressed swatch shows a 1.5px --ink ring set 6u outside the circle; the ring fades in from scale .8 (opacity .3s, transform .45s --ease). `aria-pressed` tracks the current syrup.
- ADD button (d3): absolute right 40u, bottom 40u, 72u circle in --head, white DM Sans 700 13u, letter-spacing .1em, "ADD"; hover scale 1.07.
- Title: "STACKS TWO.".

### Beat 5 — one more (`data-beat="more"`)

- `.beat-top`: eyebrow "STACKS · THE TRIPLE"; copy "A third round, dropped on warm. Same honey, more of it. No regrets, no leftovers."
- `.price`: "€16.40" / "PER STACK · SERVES ONE, BARELY".
- Three hotspot buttons (d2), 30u hit areas centred on their point, each showing a 12u --head dot with a 5u ring of rgba(184,80,26,.22); hover or active scales the dot to 1.25 (.4s --ease). Labels: Top pancake, Middle pancake, Bottom pancake.
- `#pill`: absolute, `translate(-50%, -100%)`, background --paper, 1px border rgba(63,46,18,.25), radius 99px, padding 6u × 14u, DM Sans 600 13u, letter-spacing .06em, uppercase, nowrap, z-index 12. Hidden state: opacity 0 and 6u lower; shown: opacity 1 (.25s) gliding up (.45s --ease).
- ADD (d3) and title "ONE MORE.".

### Beat 7 — told you (`data-beat="told"`)

- `.price` (d1) "€16.40" / "PER STACK · SERVES ONE, BARELY"; ADD (d2).
- Title with class `sm` (font-size 92u): "TOLD YOU. HARD TO SAY NO TO." On small screens it breaks after "TOLD YOU." (a `<br>` that is only displayed on small screens).

### Cart

- `.veil`: fixed full screen, rgba(184,80,26,.18), opacity 0 → 1 (.45s ease) when `body.cart-open`; clicking it closes the cart.
- `.drawer` (aria-label "Cart"): fixed right, full height, width min(420px, 92vw), background --paper, z-index 41, padding 28px 28px 24px, flex column. Closed at translateX(102%); opens to 0 over .65s cubic-bezier(.3,0,.15,1).
  - "CART" in Anton 34px --head; a close button "✕" (36px, 22px glyph) at top 24px / right 20px.
  - Items list (flex 1, margin-top 22px, scrolls): when empty, "Nothing on the plate yet." (15px --muted, padding 18px 0). Each row is a grid of 64px thumb / text / price, gap 14px, padding 14px 0, bottom border 1px rgba(63,46,18,.14). Thumb: 64px square, radius 10px, --bg background, the matching still as `background-size: 330% auto; background-position: 50% 64%` (a crop of the stack). Name DM Sans 700 14px letter-spacing .04em; variant 13px --muted; price 700 14px.
  - Total row: "TOTAL" and the sum, 700 16px, padding 16px 0.
  - Checkout: full width, 52px tall pill in --head, white 700 14px, letter-spacing .1em, "CHECKOUT".
  - Escape closes it; the nav CART button opens it.
- Adding from "two" pushes { STACKS TWO, "<syrup name> · 2 rounds", €12.90, thumbnail = the current syrup still }. Adding from "more" or "told" pushes { STACKS ONE MORE, "Honey · 3 rounds", €16.40, thumbnail = "three" }. Every add re-renders the list, updates the total (two decimals, € prefix), bumps the count badge and opens the drawer.

## 6. The scroll story (the core logic)

### Segments

The story is a list of segments measured in screens of scroll; the scroll progress `target` runs from 0 to TOTAL as the page scrolls from the top of `#story` to its end (`target = clamp(-storyTop / (storyHeight − innerHeight), 0, 1) × TOTAL`).

| # | Key | Length (screens) | Range | What the stage shows |
|---|---|---|---|---|
| 0 | hero | 0.35 | 0 – 0.35 | hero still (or clip 1 frame 0) |
| 1 | c1 | 2.6 | 0.35 – 2.95 | clip 1 frames 0→105, scrubbed |
| 2 | turn | 1.0 | 2.95 – 3.95 | honey still (= clip 1 end) |
| 3 | two | 1.8 | 3.95 – 5.75 | honey still + dye compositing |
| 4 | c2 | 1.5 | 5.75 – 7.25 | clip 2 frames 0→72, scrubbed |
| 5 | more | 1.8 | 7.25 – 9.05 | clip 2 frame 72 held (fallback: "three" still) |
| 6 | c3 | 1.4 | 9.05 – 10.45 | clip 3 frames 0→70, scrubbed |
| 7 | told | 0.9 | 10.45 – 11.35 | clip 3 frame 70 held (fallback: "seated" still) |

Inside a clip segment the frame is `round(p × lastFrame)` with `p = (shown − segStart) / segLength`.

### Smoothing

A displayed value `shown` follows `target` every animation frame with an exponential lerp: `shown += (target − shown) × (1 − e^(−dt / 150 ms))` (dt capped at 64 ms); it snaps when the gap is below 0.0005. Frames are chosen from `shown`, so scrubbing glides softly; beat visibility is chosen from `target` so the text reacts at once. With reduced motion the factor is 1 (no lag).

### Which UI beat is on (state toggles, fully reversible)

Exactly one beat layer has `.on` at a time (or none between beats), computed from `target`:

- hero while target < c1 start + 10% of c1 (the text leaves as soon as she starts lifting off);
- turn from c1 end − 6% of c1 until turn end − 25% of turn;
- two from turn end until c2 start + 8% of c2;
- more from c2 end − 4% of c2 until c3 start + 8% of c3;
- told from c3 end − 8% of c3 onward;
- otherwise none (clean stage during the clips).

Turning a beat off hides the hotspot pill. Scrolling back up replays everything in reverse because it is all state, not one-shot timelines.

### Frame cache (smooth two-way scrubbing)

AI clips seek badly, so each clip is decoded once at load and every frame is kept as a JPEG blob:

- Cache width CW = clamp(round(max(innerWidth, innerHeight × 16/9) × min(2, devicePixelRatio)), 854, 1280) (cap 960 below 700 px wide); CH = CW × 9/16.
- For each clip in order (clip 1, then 2, then 3): create a muted, playsinline, `crossOrigin="anonymous"` video, play it at 1×, and in `requestVideoFrameCallback` draw the current frame into a CW×CH canvas and `toBlob('image/jpeg', 0.88)` into slot `round(mediaTime × 25)`. Each blob becomes an `Image` (object URL) that is pre-decoded with `img.decode()` before it is used, so drawing never waits on a decode. Stop when mediaTime × 25 ≥ lastFrame + 0.5 or the video ends; then re-seek any empty slot (`currentTime = (n + 0.5) / 25`, await `seeked`, grab) and release the video. Without requestVideoFrameCallback, seek every frame. A 20 s safety timer forces the fill pass.
- Sub-frame blending (the key to a butter-smooth scrub): the frame position is fractional, f = p × lastFrame. Draw frame floor(f) (or the nearest decoded frame within ±11), then draw frame floor(f)+1 on top with globalAlpha = f − floor(f). Because `shown` glides continuously, the picture dissolves smoothly between the clip's 25 fps frames instead of stepping. If nothing is decoded yet, draw the clip's start still (p < .5) or end still.
- Stills load in parallel at start ("hero" first; when it loads, add class `loaded` to the html element on the next frame, with an 1800 ms failsafe).

### Placing the 1920×1080 frame on screen

The canvas is filled with #FAF2D8, then every frame is drawn into a rectangle R:

- Landscape (width/height ≥ 1.15 and width > 820): scale s = 0.92 × innerHeight / 1080; R is centred horizontally and its top is `(H − h)/2 − 0.035 × H` (lifted 3.5% to leave room for the bottom headline).
- Otherwise (portrait/phones/tablets): s = min(W × k / 1920, H × 1.05 / 1080) with k = 2.45 below 600 px wide and 1.95 above; R is centred in both directions.
- Edge feathering so the frame melts into the page: when the frame's left/right edges are on screen, draw a horizontal gradient from #FAF2D8 to transparent over 20% of R's width at each side; when its top/bottom edges are on screen, a vertical gradient over 8% of R's height.

### The dye (beat 3)

While the stage is between the start of "turn" and the start of c2 and a non-honey syrup is chosen or a dye is animating, draw the syrup stills instead of the video frame:

- Clicking a swatch starts a 760 ms transition from the current syrup (or, mid-transition, whichever side is past halfway) to the new one with a random seed.
- Base: draw the "from" still. Mask: on an offscreen canvas one third of R's size, draw a filled white blob centred at (50%, 60%) of the frame (the stack's centre) through a blur filter of max(2, 1.2% of the mask width) px. The blob is a closed 72-point polar shape: radius r = 0.185 × maskWidth × e, where e = t × (1.15 − 0.15 t) (almost linear), and per angle a the radius is multiplied by 1 + 0.16 sin(5a + seed + 5t) + 0.09 sin(9a − 1.7 seed − 3.4t) + 0.05 sin(14a + 0.6 seed); x is stretched ×1.25 and y ×0.9. Draw the "to" still into a second offscreen canvas the size of R, keep it only where the mask is (`destination-in`), and draw that over the base. Measured against the reference this gives a small central blob at ~0.27 s, most of the stack at ~0.46 s and full coverage at ~0.67 s.
- When the stage scrolls 0.02 screens into c2, the syrup resets to honey (the honey clip continues the story), and the swatches reset.

### Hover dimming (beat 5)

Pancake bands on clip 2's settled frame (frame-space y): top 360–578, middle 578–688, bottom 688–800, across x 680–1245. Hotspot dots sit at (1112, 470), (770, 640) and (1150, 752), mapped to screen through R and repositioned every render. Hovering a band on the canvas (or hovering/tapping a hotspot) makes it active: the pill shows above the band at its centre x and top y + 6 with "FRESH OFF THE GRIDDLE", "BUTTERMILK ROUND" or "HONEY SOAKED", and a dimming value eases towards 1 by 18% per frame. Dimming paints rgba(250,242,216, 0.55 × dim) over the stack region (frame x 540–1385, y 330–860) except the active band (an even-odd clip), so the other two pancakes wash out. Leaving the canvas or the hotspot eases it back to 0.

### Render loop

One requestAnimationFrame loop updates `shown`, sets the beat, applies the honey reset, and redraws only when something changed (scroll, a decoded frame arriving, a dye or dim animation still running).

## 7. Load and entrance

- The hero beat is on from the start, so its eyebrow, copy and badge are visible (they only animate when the beat toggles).
- The headline lines rise from their masks over 1 s (--ease, second line +0.08 s) once the hero plate has loaded.
- Clips cache in the background (clip 1 first). The page is usable at once; until frames arrive the stage shows the matching stills.

## 8. Small screens (≤ 820 px wide or portrait)

- --u = 100vw/430. Nav padding 16px 20px; wordmark 30px; cart text 14px; count badge 24px (12px text).
- Eyebrow 12px; copy 15px; `.hero-top` and `.beat-top` sit at top 72px with width calc(100vw − 40px).
- Hero headline and beat titles: font-size min(19vw, 104px), bottom max(28px, 4vh). The small title ("TOLD YOU." / "HARD TO SAY NO TO.") uses min(11vw, 64px) on two lines.
- Scroll badge 92px, at the right (right 18px) just above the headline: top = 100vh − max(28px, 4vh) − 2 × min(19vw, 104px) − 110px; inner circle 40px.
- Price block: bottom-right above the title (bottom = max(28px, 4vh) + min(19vw, 104px) + 22px, right 20px); number 30px, sub-line 11px.
- Swatches become a row at the right above the price (bottom = the same base + 92px), 28px circles, gap 12px.
- ADD: 60px, bottom-left at the price's height (left 20px), 11px label.
- Pill: 11px, padding 5px 11px.
- The stage uses the portrait placement from section 6, so the stack fills about 70–85% of the width, centred.

## 9. Reduced motion

`prefers-reduced-motion: reduce` turns off every CSS transition and animation (the badge stops spinning, the headline is shown without its rise), the scroll smoothing becomes instant, and no clips are cached: each beat shows its still (hero, honey, honey, three, seated), and the dye swap is a cut.

## 10. Acceptance checklist

- The stage stays pinned for the whole story and nothing scrolls sideways at 1440×900, 768×1024 or 390×844.
- Scrolling down from the hero: the text leaves, she lifts off still cross-legged, her legs straighten, she floats out of the top while the camera turns to the front view; "YOUR TURN." appears; then "STACKS TWO." with price, swatches and ADD.
- Each swatch soaks its flavour across the stack from the middle in about 0.7 s with a soft, wobbly edge; ADD opens the drawer with the chosen syrup's thumbnail, and the cart count bumps.
- Scrolling on: the syrup is honey again, a third pancake drops and settles, "ONE MORE." appears with €16.40; hovering a pancake dims the other two and shows its label.
- Scrolling on: she drops back in and sits on the three-stack; "TOLD YOU. HARD TO SAY NO TO." appears with the price and ADD.
- Scrolling back up replays every step in reverse with no jumps or stuck text.
- No console errors; all fonts and media load from the URLs above.

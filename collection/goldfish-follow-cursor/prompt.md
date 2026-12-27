# Prompt

```text
[Goldfish Follow Cursor] Prompt for a night pond where a shoal of veil-tailed goldfish follows the pointer

How to use
Paste everything below into Claude Code in an empty folder. It builds one file, index.html. No images are needed.
Change the words in [brackets] to your own. Open index.html in a browser.
Move the pointer to lead the fish. Click or tap to feed them.

Replace in [ ]
- [Still water,] [until you move.] the two headline lines
- [Move to lead them. Click or tap to feed.] the small line
- Fish colours and the CAST table, if you want another shoal

---

Build one self-contained index.html. Inline CSS and JS, one 2D canvas, no WebGL, no libraries, no image files. Only Google Fonts may load from outside.

## What it is
A dark pond at night, seen from straight above. 11 luminous goldfish with long sheer tails circle the pointer. The fish are the hero: painted scales, bending spines, layered see-through fins with fine rays. Never flat icons. The pointer leaves ripples that bend the light on the pond floor. A click drops a glowing pellet: splash, dash, scatter, calm.

## Page
- html, body: 100%, margin 0, overflow hidden, background #04202c. main#pond: fixed, inset 0, touch-action none, user-select none, cursor none only for (hover:hover) and (pointer:fine). canvas#c fills it.
- .copy: absolute, left clamp(22px,4.6vw,64px), bottom clamp(22px,5.4vh,54px), pointer-events none.
  - h1: Newsreader 300, clamp(33px,8.6vmin,82px), line-height .98, letter-spacing -.028em, #eefaf8, text-shadow 0 0 22px rgba(2,18,30,.75).
  - p: Hanken Grotesk 500, clamp(12px,1.9vmin,15px), #b4d9da, margin-top 1.1em.
- DPR = min(devicePixelRatio, 2). Size unit REF = min(min(W,H) * 1.2, sqrt(W*H) * .87). "ss" below means smoothstep.

## Water (small grid, drawn smoothly enlarged)
- Cell size = max(2, sqrt(W*H / 44000)) px. Two Float32 height fields h0, h1.
- Each 1/60 s step: v = (c + (c - old) * .992 + .26 * (left + right + up + down - 4c)) * .9915. Set |v| < 1e-6 to 0, then swap.
- drop(x, y, r, amp): subtract amp * (.5 + .5 * cos(PI * d)) inside radius r.
- Floor: soft stones from a warped Voronoi pattern (stone size REF * .06), low contrast. Colour goes from rgb(9,104,112) top left to rgb(28,38,108) bottom right, times (.46 + .74 * a soft pool of light at 56% 40%).
- Caustic light: a seamless tile, 7x7 warped Voronoi cells. Brightness = .78 * exp(-(d2-d1)/.075) * (.45 + .75*d1) + .3 * exp(-(d2-d1)/.3). Tile size 512 px. Tile width on screen = REF * .8. Read it twice, moving in different directions (about 13 and 12 texels/s, second one turned 90 degrees and scaled .83). c = .28 * (c1 + c2) + 1.24 * c1 * c2, with c1, c2 in 0-1.
- Refraction: slope gx = h(right) - h(left), gy the same, clamped to +-.5. Read the stones at + slope * 9 cells and the caustics at + slope * 14 cells. Floor light = stones * (1 - 1.5 * laplacian - .9 * (.5gx + .8gy)) * (.92 + 1.5c), plus aqua light c * 52 * stones * rgb(.55, 1.9, 1.8). Thin lines add about rgb(9,30,28), only the brightest crossings about rgb(17,59,56). The water between the lines stays dark, near rgb(5,35,50).
- Surface glow: second grid image, colour rgb(210,242,255), s = max(0, -(.55 * gx + .83 * gy)), alpha = s*s*420 + s*70 + 30c, max 125 of 255. Draw it over the fish with 'lighter', so light nets slide over their backs.
- Also move every fish point by -slope * 3.6 cells (slope clamped +-.55): the fish bend in the ripples too.

## Fish: CAST [kind, total length in REF, depth 0-1, tail length in body lengths]
vermilion .385 0 1.14 | sarasa .35 .05 1.2 | tancho .315 .1 1.16 | calico .3 .12 1.08 | vermilion .285 .2 1.05 | sarasa .265 .25 1.0 | vermilion .24 .35 1.1 | vermilion .215 .45 .95 | sarasa .195 .55 .98 | vermilion .175 .65 .9 | vermilion .16 .75 .92
Body length B = total length / 1.95. Deeper fish mix up to 42% toward rgb(10,70,92). Draw deep fish first.

Colours (base / shade / highlight / fin / fin root / ray):
- vermilion #ff4a18 #960c0e #ffb060 / #ff5828 #d61c10 #ffcea0
- sarasa (white with red patches) #f0e2e4 #b07080 #ffffff / #facec8 #f03e24 #ffffff
- tancho (pearl with one red, uneven cap on the head) #eae6f2 #807aac #ffffff / #ced0f2 #e2def6 #ffffff
- calico (blue-grey, red patches, ink specks) #8eb6de #263a76 #e2f2ff / #b0d0f6 #5468ba #ecf6ff

### Skin: paint per pixel once per fish, straight pose, about 300 px per body length
- Half width by position u (0 nose, 1 tail root), in B: 0 .044 (round nose), .03 .082, .08 .118, .15 .146, .24 .178, .34 .204, .44 .21, .55 .19, .67 .147, .8 .094, .9 .064, 1 .054.
- Across the body use angle = asin(y / halfWidth), so scales get narrower at the sides like on a round body. Light = cos(angle)^.75.
- Overlapping scales from u .27 to .95: rows at u * 23, across angle * 4.2, every other row shifted by half, disc radius .84, the front scale covers the next one. Each scale: dark root, bright thin rim, own random brightness. They must read as shingles, not stripes.
- Patches come from noise with a crisp edge (ss .5 to .54). Sarasa patches, the tancho cap and calico patches are all #ff4a18. Calico also has ink specks #181834 (88%). White fish blush to #ffb0a4 at the sides. Vermilion has no patches, only a soft drift toward orange #ff8028.
- Head has no scales: curved gill line at u .262, fine bumps, two dark nostrils, a dark seam along the back.
- Eyes: at u .122, y +-.131 B, radius .029 B. A skin-coloured bulge, dark brown ring, black pupil on the outer side, a tiny white spark. They stick out of the body outline by only about .025B. Small and natural, not cartoon.
- Second skin for shine: random bright scales plus a soft wet stripe along the back.

### Spine and drawing
- 11 body joints, nose to tail root, plus 6 more joints behind them that belong only to the tail veil. The fish's position (x, y) is on the spine at u .3, so the nose is .3B ahead of it.
- The heading passes down the spine with delay: each angle follows the one before it at rate 26/s (the 6 veil joints 11/s, so the veil swings late), max bend .24 rad per joint.
- Swim wave added to each angle: (.05 + .3 * effort) * (.16 + 1.05u*u) * sin(phase - 2.7u). phase speed = 2.3 + 15 * effort per second.
- Draw the skin as 12-24 thin slices along the spine from tail to nose, each 1.55 slices wide so no gaps show. Then the shine skin with 'lighter', slices without overlap, alpha .42 + .58 * a slow moving wave.

### Fins (this makes or breaks it)
- 8 fans per fish: tail = 2 lobes x 2 layers (12 rays each), front side fins at u .285 (8 rays, .4B), rear side fins at u .53 (6 rays, .34B). 6 segments per ray, smooth curves.
- Tail lobe: rays spread from -.1 to 1.22 rad (lower layer) or .98 rad (upper layer), times (.52 + .48 * open). Each ray leaves wide and bends back along its length. Angle along the ray = spread * (1.12 - 1.25 * bend * t*t), bend .5 lower layer, .62 upper layer.
- Tail ray length, u 0 inner to 1 outer: .6 + .42 * ss(0, .62, u) - .3 * ss(.68, 1, u). Inner 60%, middle 102%, outer 72%: a notch between the lobes and a rounded outside. Lower layer * .92. Ruffled edge: * (1 + .035 * sin(23u + fish number) + .03 * sin(15u + phase*.35)). Join ray tips with curves that bulge 3.5% outward.
- Side fins, angle from the backward axis: front .3 to 1.45 * (.45 + .55 * open) + .2 * sin(phase*.55 + side*.8); rear .12 to .95 * (.45 + .55 * open) + .08 * sin(phase*.7 + side). side = -1 or 1. bend .42 and .5. Length * (.62 + .38 * sin(PI * (.25 + .62u))).
- Movement along each ray: the delayed spine angle + .34 * t * ((.35 + .9 * effort) * sin(phase - 2.7 - 3.1t - .5u) + .3 * a slow wave at 1.7 rad/s). slow wave = sin(1.7 * time + 2 * fish number + 5.2u - 3.4t + side + 1.7 if lower layer).
- What keeps the tail loose, not stiff or mirrored: (a) the veil has its own 6 late joints, so in a turn the whole tail trails to one side; (b) the swim wave goes the same way in both lobes, not mirrored; (c) the slow wave differs by side, layer, ray and fish; (d) the wave grows with t, so roots are calm and tips move most; (e) spread angles also shake by .035 * sin(15u + phase*.35 + side). Never draw one lobe and flip it.
- open eases to 1 - .5 * effort: the tail closes in a burst and blooms in a glide.
- Paint each fan: (1) whole shape with a radial gradient from the root: fin-root colour alpha .95, .8 at 16%, fin colour .5 at 42%, .3 at 75%, ray colour .34 at the edge; (2) each panel between two rays again, lighter or darker by sin(u*15 + phase*.35), like pleated silk; (3) rays in the light colour, .0062B wide; (4) two finer rays per panel in the outer part, .0033B; (5) a thin pale outer edge.
- Order: lower tail layer, side fins, body, upper tail layer, a small leaning back fin (u .33-.70, height .15B).
- Shadow: draw all outlines in #010a16 at 1/5 size, shrink by half again, enlarge at alpha .66, shifted down right by up to REF * .052 (less for deep fish). Soft coloured glow under each fish: radial, radius 1.1B, alpha .24.

## Movement
- Each fish circles the pointer at its own radius REF * (.21 to .44) + .1B. Every fourth one swims the other way.
- Separation: fish closer than .68 * (B1 + B2) push apart, force = 8 * (1 - d/r)^2 (6 while feeding), plus a gentle position push when very close.
- Turning needs speed: max turn = min(3.1, speed / (.42B)) rad/s; 5 while feeding or at the bank. Nobody spins on the spot.
- Burst and glide: burst .32-.72 s, then rest .5-2 s. effort rises at 9/s, falls at 2.6/s. Top speed = REF * (.075 + effort * .42). Feeding 1.02 and scattering .72 instead of .42. Speed rises at 5.5/s, falls at 1.25/s.
- Steer away from the edges within 1.15B, and push back softly within .5B. Fish avoid the headline unless there is food.

## Pointer, food, idle
- Pointer: a small pearl of light (#fff6dc, radius about REF * .007) with a halo and a warm glow of radius REF * .34 on the water. Every REF * .022 of travel: drop radius REF * .017, amp .4-1.25 by speed.
- pointerdown: drop radius REF * .03, amp 2.6, 11 beads fly out .34-.59 s and each makes a tiny ripple, a glowing pellet #ffe9a8 stays. Fish react after .06 s + distance. The first mouth to reach it eats it (not before .25 s): new ring, all scatter for .35-.65 s, then return. Max 4 pellets; an uneaten one goes after 7 s.
- Auto demo: runs on load, and again when 3000 ms have passed with no pointermove or pointerdown and no finger down. The light glides on a figure eight: x = W*.54 + sin(a) * min(W*.27, REF*.42), y = H*.43 + sin(2a+.5) * min(H*.2, REF*.2), a = t * .62 (H*.4 on tall screens). Move toward the path at rate 3/s, so it never jumps. It feeds after 1.5 s, then every 7 s. Any real input stops it at once.
- Before the first frame, run 200 steps, so the shoal is already swimming.

## Depth at the edges
- Three dark lotus pads partly outside the frame: two at the top right, one at the bottom right. Notch, forked veins, pale rim, dew drops. Radial gradient #2c7a6c, #124c50 at 55%, #0a2c3e; veins rgba(150,232,204,.34); rim rgba(196,255,232,.85) top left fading to dark bottom right. Paint each pad once into a helper canvas. Its shadow is a plain circle in the fish shadow pass, shifted REF * (.05, .085). Six small pink petals drift and get pushed by ripples.
- A soft dark gradient in the bottom left keeps the headline readable.

## Speed and settings
- The water image is the biggest cost. Step the waves every 1/60 s, but repaint both water images (floor and glow) only every second drawn frame. Fish, pointer and shadows are drawn every frame. Nobody sees the difference.
- Keep a second copy of the caustic tile turned 90 degrees for the second read, so both reads run along memory rows. Work out the fin waves with sin(a - b) from small tables (one entry per segment, one per ray), not one sin per point. Fish deeper than .4 use fewer rays: 9, 6, 5. Skip pleats weaker than .12, and the finer rays on the lower tail layer of fish deeper than .15.
- Goal: about 7 ms of script per drawn frame at 1280x800.
- Fixed 1/60 s steps, at most 3 per frame. Stop when the tab is hidden. If the average frame is over 21 ms, lower DPR by .5 (not below 1).
- Never read the main canvas back. Keep helper canvases at least 200x200 so they stay on the GPU.
- prefers-reduced-motion: no loop, no input. Run the scene ahead, drop one pellet, 26 more steps, and show that one frame. Redraw on resize.

## Check before you finish
- Zoom in on the largest fish: scales, eyes, gill line, fin rays and several sheer layers are visible. If it looks like an icon or a tadpole, redo it.
- No gaps or stripes on a bending body. White fish keep their scales and do not burn out.
- Fish never spin on the spot, pile up on the pointer, or leave the pond.
- Ripples bend the light net and the fish. A click gives splash, dash, scatter, calm.
- 640x480: the largest fish is about a third of the height. 390x844: headline readable, a finger leads and feeds, the page does not scroll.
- After 3 s idle the demo returns without a jump.
- About 60 fps at 1280x800. No console errors. Reduced motion shows one rich still.
```

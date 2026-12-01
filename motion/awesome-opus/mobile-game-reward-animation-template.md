# Motion — Mobile game reward animation template

Sumber: Awesome Opus 5.5 Video Prompts — Li-Evan (GitHub) (https://github.com/Li-Evan/awesome-opus-5.5-video-prompts) — kreator: @op7418
Diambil: 1 Des 2026 · Status: teks penuh (publik, gratis). Hak cipta prompt tetap pada kreatornya; arsip untuk pakai pribadi dengan atribusi.

## Prompt
```
Make me an original mobile game "highlight moment" animation: [subject, e.g. opening a chest / rank promotion / achievement unlocked / boss drop / character level-up].
Build it as a single web page file that opens directly (HTML + CSS + JS); one click plays the whole thing, and the effect should match the result / reward sequences of commercial mobile games.

[World and style]
- Original art. Do not imitate the IP, characters or logos of any existing game.
- Cartoon mobile game style: highly saturated colors, a consistent dark outline (e.g. #1A1033), round and chunky shapes.
- The color scheme upgrades with the tier: [tier ladder, e.g. common green → rare blue → epic purple → legendary gold]. Every tier-up switches the main color, the glow color and the background tone.
- Titles use a round, chunky game font (such as Titan One / Lilita One), with a black outline and a drop shadow; the text "slams" into the frame letter by letter with a bounce.

[Main object: make it real 3D]
- Model it in Three.js, not with flat SVG textures. It needs thickness, bevels, and structural details that fit the object (plank seams, rivets, edge trims, gem facets, latches, etc.); details like plank seams are built from real geometry, not painted-on black lines.
- Shading uses toon steps (MeshToonMaterial with a 3–4 step gradient map), with three lights: a key light, a sky light, and a rim light in the tier color.
- Outlines come from post-process edge detection: render a normal map + depth map, then draw lines with a shader. Thick outer silhouette, thin lines where parts meet, consistent thickness throughout; also add 1.5x supersampling and multisample anti-aliasing.
  Don't use the "scaled-up black backface" outline; its thickness is uneven and it breaks at corners.
  Loosen the depth threshold and rely mainly on normals for seams, or surfaces seen at an angle will sprout fine diagonal streaks.
- Moving parts must really move, e.g. the chest lid swings open on its hinge, the medal spins around its vertical axis.
- When idle, the object slowly turns left and right so we can see its sides and thickness, while gently bobbing up and down; underneath there is a soft shadow that changes with its height.

[If the frame has 2D illustrations (card faces, reward icons, characters)]
- Three-tone cartoon shading: base color, blocky shadow color, highlight color; don't use a single gradient.
- Vary line weight: thick outer outlines, thin inner structure lines.
- Each character or object has its own expression and pose; don't let everything share the same face.
- Draw a shadow underneath so the subject "stands" in the frame; backgrounds use different patterns by attribute, don't use the same radial lines everywhere.

[Pacing: five stages, none can be skipped]
1. Ready: the object idles and floats, shakes every few seconds to hint that it can be clicked, and a "点击" hint shows at the bottom.
2. Tier-up: each click makes the object jump, spin once in the air, squash on landing and bounce back; at the same time it switches to the next tier's color, flashes, pops a ring of particles, and the title updates.
3. Charge (about 1 second): the object shakes harder and harder, light leaks through the gaps, surrounding particles are sucked toward the center, and the sound effect keeps rising in pitch; at the last moment it squashes hard.
4. Burst: a bloom flash spreading out from the burst point, screen shake, a camera push-in, layered shockwaves, thin streaks of light shooting out, sparkle stars, coins and gems (spinning). Higher-tier bursts must be clearly stronger. Confetti is used only once, at the very climax; no screen full of confetti.
5. Reveal and payout:
   - Reward cards fly out of the object along an arc, settle with overshoot and a wobble, and the numbers roll up.
   - Rare items get a rainbow shimmering border and a "NEW!" corner badge.
   - After tapping to claim, coins and gems fly along Bézier curves into the balance at the top right, and the balance bumps each time one arrives.

[Reveal stage: let the hero own the frame]
- When the highest rarity is revealed, the other elements retract or fade out, and behind it comes a clean gradient backdrop with slowly rotating soft light; don't put the hero on a cluttered background.
- When the backdrop appears, hide the other 3D objects in the scene, or the post-process outline will draw their contour lines onto the backdrop.
- The hero's outer glow goes behind the object and only spills from the edges; it must not sit in front of the object and blur it into a white blob.
- You can add a ring of stardust trails circling the hero, but the orbit must stay fully outside the hero's silhouette and never sweep across the front of the object.

[Light effects: must be soft, no hard edges]
- Background rays: use conic-gradient with gradient transitions, not color blocks with knife-cut edges; stack 2–3 layers with different density and rotation speed.
- Light pillars: 5–7 blurred beams fanning out, each flickering slightly in brightness; add a soft glowing core at the base, with light dust slowly drifting up in the light.
- Flash: a radial bloom from the burst point (mix-blend-mode: screen), strength no more than 0.8; don't overexpose the whole screen to pure white.
- Particles: every spark has a low-opacity halo; shockwaves use three stroke layers (wide and faint, medium, thin and bright).

[Materials and UI]
- Frames, nameplates and buttons need a sense of material: brushed-metal gradients, bevel light bright at the top-left and dark at the bottom-right, inner shadows; the inlays change with rarity (steel rivets → silver frame with gems → gold frame with diamonds plus a small crown).
- Don't cram small numbers onto the small cards; put detailed stats in the info panel at reveal time, where the numbers roll up and a "▲+value" pops out.
- Textures drawn on Canvas must be at least 1.5x the largest on-screen display size, or they will look blurry when scaled up.

[Animation principles]
- Orchestrate with GSAP timelines. Every motion has squash and stretch, overshoot and elastic bounce-back; nothing moves at constant speed.
- Write the particle system yourself in Canvas 2D: gravity, drag, lifetime, additive blending, and three motion types: "suck in", "curved flight" and "orbit".
- Don't use CSS 3D perspective to flip large elements; when scaled up and turned sideways they get projected into a flat plane filling the screen. Do every 3D flip in WebGL.
- For all looping "shake" and "breathing" tweens, kill them and reset to zero first when switching state, so they don't finish a frame after the stop command and set the value back.

[Sound]
- Synthesize everything in real time with Web Audio, no audio files: jump, landing, tier-up chord, rising charge tone, explosion low end plus noise, pop, count ticks, coin clinks, victory fanfare.
- Initialize audio only on the first click; put a mute toggle at the top right.

[UI and engineering]
- Top HUD: mode switch, coin and gem balances, mute button.
- It must also work at phone width; respect the "reduce motion" setting (turn off screen shake, fewer particles).
- The animation state machine must be rigorous: ignore clicks while an animation plays; no swallowed clicks or broken states.
- Target 60fps. On first open it must already show the full idle scene, not a blank screen.

[Self-check before delivery]
Take one screenshot each at the charge, burst, reveal and payout moments, and check them one by one:
- Is the hero blocked by glow, particles or text?
- Is anything overexposed into a white blob?
- Is the background cluttered, are there stray outline lines?
- Can the small text be read?
- After payout, is anything still shaking when it shouldn't be?

Finally tell me: how long each stage lasts, and which parameters adjust the intensity of the sequence.
```

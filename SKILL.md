---
name: combined-explanation-ms-skill-v8
description: Combined Explanation MS Skill V8 — one auto-select explanation-video skill with two modes approved by Shahin 18 Dec 2026. Mode V10 map-route vertical (1080×1920): satellite-style map, orange region, glowing focus, self-drawing route, legend, hero-number badges. Mode V11 3D-reconstruction horizontal (1920×1080): low-poly pseudo-3D scene, moving camera, cutaway, glowing named part, leader-line labels, data HUD. Auto-selects by topic — geography/route/journey → V10, how a machine/system works/inside/cutaway → V11 — with direction rules, bigger text, visual–voice match, no repeated visual, geography never invented, approval gates.
---

# Combined Explanation MS Skill V8

## Quick start
Version 1.0.0 (18 Dec 2026). Combines **Motion Graphics MS V10** (map-route vertical) + **Motion Graphics MS V11** (3D reconstruction horizontal), both approved by Shahin 18 Dec 2026 17:22 SGT. Source technique: TechDEO page analysis (`~/workspace/skill-reference-analysis/techdeo-2026-12-18/ANALYSIS.md`, 12/12 videos) — technique only, no content, footage, music, faces or branding copied. The original V10/V11 skills stay installed; this is the single entry point that chooses between them.

**Required inputs:** topic, verified facts with sources, Bengali script, voice choice, channel/page name, orientation needed.
**Output:** one explanation video in the selected mode (below) + thumbnail. Hook ≤10s, conclusion at end.
**Approval gates (never skip):** topic → script approval → elements shown (map reference for V10 / scene list for V11) → Shahin decides/approves format → render → frame-check contact sheet → show → upload only with permission. Seeing a script/video is not permission. Never render unseen.

### Direction — which mode, when (auto-select)
State the picked mode + one-line reason before building, so Shahin can change it. **Shahin naming a mode/style always overrides auto-select.**

| Signal in topic/script | Mode | Why |
|---|---|---|
| Map, route, journey, distance, border, river course, metro/rail line, migration, historical march, "A থেকে B কীভাবে/কতদূর", which places/regions | **V10 map-route vertical** | The map itself is the stage; route draws as places are named |
| How a machine/vehicle/system works, inside a thing, cutaway/cross-section, sensor, tunnel/mine, dam/bridge, tower/network, science mechanism, "ভেতরে কী হয়" | **V11 3D reconstruction horizontal** | Camera flies/pushes into a 3D scene and opens it up; flat cards/map cannot show inside |
| Both (e.g. train route + how the train system works) | Split: route part V10, mechanism part V11 as separate videos, OR ask Shahin one question with proposed default | One video = one stage; mixing map and 3D scene in one video breaks both |
| Neither (list, AI tool, presenter, UI cards) | Not this skill — route via Combine Document MS Skill V7 (V1–V9) | V10/V11 only when geography or inside-a-thing is the story |

**Orientation/channel direction:** V10 is vertical 1080×1920 (Reels/Shorts/TikTok; সিঙ্গাপুর ব্রাদার্স all vertical, Gen Z all vertical, FB Reels vertical). V11 is horizontal 1920×1080 (YouTube all horizontal, FB big videos horizontal). If channel orientation conflicts with topic mode (e.g. map topic for YouTube horizontal, or mechanism topic for a vertical Reel), flag it to Shahin with a proposed default before rendering — do not silently rotate a mode. Vertical V11 / horizontal V10 are untested variants: ask first.
**Rotate for variety:** on the same channel, do not run the same mode/visual treatment back-to-back when the topic allows the other.

## 1. Purpose & scope
**Problem it solves:** explanation videos fail when the visual cannot carry the idea — routes/journeys are unfollowable in words alone, and "how it works" needs to see inside a thing. One skill, two proven stages, picked automatically by topic signal so no time is lost choosing.
**In scope:** Bengali explanation videos in V10 or V11 mode exactly as specified below; verified facts only; plain Bengali, no jargon; source small on screen/in caption, never spoken; AI label/disclosure; page name small in a corner, never an end-card.
**Out of scope:** presenter-led/stock documentary, flat UI/list explainers (V7/V8), dark-lime tech UI (V9), pastel diagram (V1), bubble/presenter/hidden-tools (V3–V5), Islamic subtitle routing (V1+V2 subtitle rules still govern Islamic), copied reference content/branding, invented geography/mechanism/numbers, photorealistic generation as the main V11 scene.

## 2. Fixed vs variable elements
### Fixed in both modes
| Fixed every run | Variable per topic |
|---|---|
| **BIG TEXT: headline ≥88px, subtitle ≥48px (V10 vertical ≥54px) @1080p**; reference text was small — ours is bigger (Shahin) | Topic, facts, hero number, script, voice, music |
| **VISUAL–VOICE MATCH: scene visual = spoken subject; element/glow/badge appears exactly on its naming word; spoken number = on-screen hero number** | Scene/leg count, camera path |
| **No repeat visual: every scene/leg changes angle, distance, state, highlight or card; never the same static image twice** | Which visual per scene |
| Hook ≤10s (shocking number/question + subject in first frame, only if honest), conclusion at end | Hook wording |
| Voice first, timing measured (`ffmpeg silencedetect` / per-line durations) — never guessed | Voice (channel voice rules apply) |
| Smooth ease-out motion, normal speed always (fix slow voice/motion, never deliver slow), text measured inside its box/pill, Bengali shaping checked (Baloo Da 2 / Hind Siliguri / Noto Sans Bengali, `~/workspace/fonts/`) | Page name in corner |
| Soft copyright-free music at half volume; **no music in Islamic content**; loudnorm I=-16, TP=-1.5 | Music track |
| Thumbnail generated while making the video, uploaded after the video on Facebook/YouTube; frame-check contact sheet before showing; new filename per version | Thumbnail subject |

### Mode V10 — map-route vertical (1080×1920)
| Fixed | Variable |
|---|---|
| Satellite-style drawn map full frame (never a copied map image without licence); country/region orange, focus region glowing red with white outline | Region/route/places; route colour (cyan/yellow/pink) |
| Route line **draws itself** leg by leg between labelled places as the voice names them; camera zooms/pans following the route; stop dots appear as reached | Legs/stops, camera path |
| Legend top-right; circular white hero-number badges (`320 KM`, `৬ ঘণ্টা`, year, count) + label pill, **dashed leader line** to the exact map point, badge pops on the spoken number | Badge numbers/labels (verified only), legend entries |
| Big hook text top, accent words coloured; Bengali subtitle bottom white bold on dark pill, keyword/number coloured, ≥54px; place labels ≥44px, legend ≥38px, badge number ≥64px | Script lines |
| **Geography never invented:** trace/redraw from a real map reference/blueprint of the actual area/period; simplified drawing labelled on screen `স্কিম্যাটিক মানচিত্র`; labels never cover route/key geography | Exact vs schematic (flag to Shahin) |
| Metro variant allowed: dark map, neon line pills, station dots along the line, info card bottom-left | Line colours/names |

### Mode V11 — 3D reconstruction horizontal (1920×1080, 30fps)
| Fixed | Variable |
|---|---|
| Low-poly 3D-style scene: code-drawn pseudo-3D/isometric (extruded faces, three shading levels, facet ground, soft shadow) or generated plates in the same low-poly look, exact subject match | Subject (train/tower/tunnel…), setting (day landscape / dark navy studio) |
| Camera moves every scene: fly-over, orbit or push-in to the named detail; never static, never jerky | Move type, focal point |
| Cutaway/cross-section scene for the "inside" moment | What is opened, internal parts |
| Glowing highlight (warm orange/red halo + bright core) on the exact part being named, from its naming word; leader-line label pills (white Bengali ≥36px, line + dot to the part) | Part, label wording (Bengali first) |
| Data HUD card (dark navy, cyan outline) bottom-left when a number is spoken: number counts to the spoken value, bar/graph draws, limit marker labelled; HUD number ≥72px | Metric, value, unit, limit |
| Headline top-left ≥88px white with yellow accent bar; subtitle black pill bottom-centre, white Bengali ≥48px, keyword/number yellow | Headline/script words |

A conflict with any fixed element is raised with Shahin, never silently drifted from.

## 3. Actionable steps (each output feeds the next)
1. **Auto-select mode** from the direction table; state mode + reason in one line. Shahin override wins. Output: mode decision.
2. **Verify facts** from trusted sources (places/distances/times for V10; mechanism/numbers for V11). Unverifiable = leave out and say so. Output: fact list with sources.
3. **Reference/elements:** V10 — real map reference/blueprint, trace plan, schematic-or-exact decision. V11 — scene/element list, code-drawn vs generated plates, exact subject check. Output: elements shown to Shahin (he may add).
4. **Script + visual column:** hook ≤10s; beside each line the exact visual (leg draws / badge pops / camera move / glow part / HUD value) and its naming-word trigger. One idea per scene/leg. Plain Bengali. **Gate: Shahin approves script + format.**
5. **Voice first**, then measure timing with `ffmpeg silencedetect`; all scene/route/glow/subtitle times from measured voice.
6. **Build:** V10 map (terrain base, orange region, red focus, labels off the route, legend) or V11 scenes (wide establishing → push-in detail → cutaway → data HUD → result/CTA, adapted to topic, always varied).
7. **Animate:** V10 route draws on spoken place names, badges pop on spoken numbers; V11 camera moves, glow pulses on named part, labels/HUD count to spoken values. Ease-out, normal speed.
8. **Subtitles** per mode spec, keyword coloured/yellow, synced line by line, no Bengali tofu, keyword split only at word boundaries.
9. **Music + loudness:** soft copyright-free half volume (none for Islamic), loudnorm I=-16 TP=-1.5.
10. **Frame-check:** contact sheet (one frame per scene/leg + badge/glow moments): subject = spoken line, place positions vs reference (V10), glow/label on correct part (V11), numbers match spoken, text inside safe zone, no repeat, normal speed. Fix only broken frames, new versioned filename.
11. **Thumbnail + show:** thumbnail with the video; show video + contact sheet; upload only with permission, AI label on, thumbnail after upload on Facebook/YouTube, short caption, hashtags at end, source small.

## 4. Do's & Don'ts
**Do:** pick mode by topic signal and say why; trace maps from real references and label schematics; glow/badge exactly on the naming word/number; change visual every scene/leg; big text; verified numbers only; state elements before building; rotate mode on a channel for variety.
**Don't:** invent coastlines/borders/place positions/mechanisms/numbers; copy reference videos, branding, logos, map imagery or music; mix map stage and 3D stage in one video; repeat a visual; small text; subtitle/label covering route, badges or the glowing part; glow a part the voice is not naming; generic/near-enough subject (wrong vehicle/phone/place); end-cards; slow voice/motion; render or upload without permission; silently rotate orientation against channel rules.

## 5. No guessing / unknowns
Known unknowns from the reference: exact font, map/3D tool, easing curves. Approved defaults: Baloo Da 2 / Hind Siliguri / Noto Sans Bengali, Poppins for Latin numerals, code-drawn pseudo-3D (V11), drawn satellite-style map (V10), ease-out cubic — marked as assumptions where used. Any unclear point (mode when topic is both/neither, route variant, stops shown, schematic vs exact, vertical V11/horizontal V10, realistic render, music on Islamic) = one concrete question to Shahin + proposed default before rendering. Generated plate that does not look like the exact subject → redraw/regenerate, never ship near-enough.

## 6. Practical usability
**Run order:** mode pick (state reason) → facts → reference/elements → script+visual column → approval → voice+silencedetect → build → animate → subtitles → music/loudnorm → contact-sheet frame-check → thumbnail → show → upload with permission.
**Distinct from siblings:** V7 text-animation, V8 light-cream UI, V9 dark-lime tech, Combined 3 Skills V7 (V7+V8+V9), Combine Document MS Skill V7 (master router over all). **This skill = explanation only: geography/route (V10) or inside/how-it-works (V11).**

### Prompt template
"Combined Explanation MS Skill V8 দিয়ে [topic] নিয়ে explanation video বানাও। আগে mode বলো: map/route/journey হলে V10 vertical, machine/system কীভাবে কাজ করে/ভেতরে কী হয় হলে V11 horizontal; আমি mode বললে সেটাই। Verified facts only, geography বানাবে না (real reference trace, simplified হলে 'স্কিম্যাটিক মানচিত্র'), headline ≥88px, subtitle V10 ≥54px / V11 ≥48px keyword coloured, visual voice-এর সাথে exact match, element naming word-এ, প্রতি scene-এ আলাদা visual, normal speed, frame-check contact sheet সহ দেখাও। Upload আমার permission ছাড়া নয়।"

### Checklist
- [ ] Mode auto-selected by direction table, reason stated; Shahin override honoured; orientation matches channel or flagged
- [ ] Facts verified with sources; on-screen numbers = spoken numbers
- [ ] V10: map traced from real reference, schematic labelled, labels off route; V11: exact subject, cutaway present
- [ ] Script + elements approved before render; hook ≤10s; conclusion at end
- [ ] Voice timing measured (silencedetect); route/glow/badge/HUD on naming word/number
- [ ] Headline ≥88px, subtitle ≥54px (V10) / ≥48px (V11), keyword coloured, no tofu, text inside boxes
- [ ] No repeated visual; camera/route motion smooth, normal speed
- [ ] Page name small in corner, AI label, source small, thumbnail ready
- [ ] Contact sheet frame-checked; shown to Shahin; upload only with permission

## Examples
- `examples/v10-map-route-example-20s.mp4` — Dhaka→Chattogram train route, ~20s vertical schematic map (labelled স্কিম্যাটিক মানচিত্র), route draws through Narsingdi → Bhairab → Akhaura → Cumilla → Feni → Chattogram, badges `320 KM` / `প্রায় ৬ ঘণ্টা`.
- `examples/v11-3d-reconstruction-example-20s.mp4` — train axle detector, ~22s horizontal: wide train → sensor push-in → cutaway bearing → HUD ৯২°C → stopped train CTA.

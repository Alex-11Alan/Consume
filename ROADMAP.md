# CONSUME
Current build: V1.11 animation foundation, index.html. V1.10 archived. Illustrated atlases pending.

## Roadmap
- V1.4 Core gameplay: smarter enemies, sprint, smooth camera and consumption.
- V1.5 Graphics redesign (implemented): organic creatures, animations, lighting, particles, UI.
- V1.6 Growth and evolution (implemented): visible stages, three specializations.
- V1.7 Biomes and ecosystems (implemented): five distinct regions, seamless transitions.
- V1.8 Design and refinement (implemented): preset skins, minimal HUD, translucent controls, restrained visual palette. Advanced customization dropped to preserve simplicity.
- V1.9 Gameplay balancing and replayability (implemented): fairer spawns, sprint recovery, growth and run summary.
- V2.0 Personal records and achievements.
- V2.1 Audio, accessibility and optimization.
- V2.2 Commercial release candidate: testing, asset rights, platform SDK and optional rewarded ads.

## Development workflow
Read index.html before editing. Preserve existing functionality and commit each tested update. Keep this roadmap current. Mobile Safari is the primary target; prevent joystick gestures from scrolling the page. Preserve simple consume-grow gameplay. Map 2600 x 2600, 55 enemies, spawn mass below 100, consumption threshold 1.2x unless deliberately rebalanced. Git history is the source of truth. Public hosting via GitHub Pages from main root; enable in repository settings.

V1.6: circular core overlap >50% of smaller body, 1.2x mass eligibility unchanged. Start menu and saved cosmetic preferences. Stages at 10/40/100/250/600/1500 mass. Path bonuses at 40 mass: Predator +20% prey gain, Guardian +20% nutrient gain, Phantom +12% speed. Advanced customization remains planned for V1.8.

V1.7: five blended terrain regions, regional decorative formations, nutrient colors, values and spawn density, regional enemy personality pools and spawn mass caps, terrain minimap and current biome indicator. No environmental damage or movement restrictions added.

V1.8 design direction: prioritize consume-grow-survive, avoid feature bloat. Existing evolution and biome mechanics retained. Reassess future modes before expanding scope.

V1.9: spawn mass capped by player mass and region, spawn exclusion radius increased, 55% prey mass transfer, matched speed scaling, sprint drain 30/s and recovery 18/s with 30% exhaustion recovery threshold, death summary and danger labels. No extra modes.

V1.9.1: player-mass logarithmic difficulty scaling; 22% rival enemies, increased enemy nutrient/prey conversion, movement and vision, pursuit prediction, population target 55–73, spawn mass <=99. Early enemy speed and growth reduced. No automatic enemy mass grants. Balance requires playtesting.

V1.10 Voidborn: procedural layered shadow creature renderer, six renamed evolution stages, Veyrith/Nythral/Kharvoss/Ashvyr/Orravex, crystal pickups and violet UI. Concept art is target, not exact sprite implementation. Next polish: distinct silhouettes, terrain textures, effects, performance testing.

V1.11: shared procedural frame cache, smoothed facing, adaptive enemy animation rates, animated preview, optional 4x4 PNG atlas loader (assets/wisp.png, shade.png, wraith.png, revenant.png, dreadborn.png, sovereign.png). Actual illustrated atlases not uploaded; procedural fallback active. Mobile testing pending.

V1.12: Obsidian/Ethereal HUD committed; full-screen arena, angular essence counter, translucent controls, compact minimap, Surge label, refined menu. V1.11 archived. Enemy species and illustrated atlases pending; device testing pending.

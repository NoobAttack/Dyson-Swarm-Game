# Progress

## Done
- M1: Tier 1 core loop. Click to collect, 6 buildings, x1/x10/x100/Max buying, milestone doublers, number formatting, localStorage save, offline progress (8h cap), export/import/reset.
- M2: Tier 2 heat. Every energy building makes heat. 3 radiator buildings remove heat and add capacity. Heat bar in the HUD. Above capacity, output ramps down smoothly to a 25% floor and never stops. Tuned in `HEAT` and `BUILDINGS`.
- Stats panel (`STATS`) and 5 achievements with small bonuses (`ACHIEVEMENTS`). Pulled forward from M6.
- UI pass: starfield background, fonts, tier badge, floating click numbers, purchase flash, mobile layout.
- Upgrades: 14 one-time purchases in the `UPGRADES` table. Each row shows a generated line that says exactly what it changes, and building rows show per-unit numbers with upgrades included. Lost on Ascend.
- M3: Tier 3 logistics, built as supply lines instead of a plain transport cap. Mass Drivers build Swarm Satellites, Asteroid Miners build Mass Drivers, Disassemblers build Miners. This needs transport from Cargo Tugs and Bulk Freighters. With too little transport every line slows by the same share. With none, nothing is built. Supplied units make energy and heat, but do not raise prices or count toward x2 milestones. Tuned by `feed` and `haul` fields in `BUILDINGS`.
- M4: Ascend. Resets energy, buildings, heat, and upgrades for Dark Matter. Every Dark Matter earned adds +5% output forever. Dark Matter also buys permanent upgrades (`DM_UPGRADES`): less heat made, more cooling, more transport. Tuned in `PRESTIGE`.
- Phone layout: bottom tab bar (Build, Upgrades, Ascend, Stats) so only one section is on screen at a time. Build tab has Energy / Cooling / Logistics chips. Tabs show a badge when something is affordable, chips show a red dot when that area needs attention. On phones the HUD is compact and sticks to the top, rows are short (tap a row for full details), buttons are at least 48px tall, and messages are a toast above the tab bar. Tabs are data (`TABS`, `GROUPS` in the UI section). No save change.
- Welcome Back screen: when you return after more than a minute away (page load, or a sleeping tab waking up), a popup shows how long you were gone, the energy earned, average income, units the supply lines built, heat on return, and a warning if you overheated or hit the 8h cap. `simulateAway()` builds the report, `showAway()` draws it. No save change.
- Thermal clarity: the core rule is now spelled out. If heat made is above cooling you WILL overheat, because capacity is only a buffer. The HUD shows a verdict (safe or not, where heat will settle, output when settled, time until throttling, cooling you are missing) and a dashed marker on the bar for the settle point. Every building row previews what buying it does (`+heat/s`, whether it crosses into overheating, settled W/s before and after). Heat and cooling upgrades show the outlook before and after. The Cooling tab has a "How heat works" panel with a per-building heat breakdown and how many radiators fix it. The Cooling chip now warns as soon as heat made passes cooling, not only after throttling starts.
- Supply lines explained: the Logistics tab has a "How supply lines work" panel with a plain-language description, a supplied-share bar, how many Tugs or Freighters you need for full speed, and one line per supply line showing its real build rate, cargo use, and units built so far.
- Boot screen: a 5 second loading screen on a black space background. A gold satellite silhouette bobs over a faint ghost copy, with warm and violet smoke drifting behind it. Below are the word Loading, a boxed segmented loading bar, rotating status text, and a percentage. Tapping after about a second skips it. The Welcome Back screen waits until it is done. Tuned by `BOOT_MS` and `BOOT_STEPS`. No save change.
- Press ripple: pressing any enabled button sends a soft wave out from the touch point, clipped to that button. One listener covers every button (white on dark buttons, dark on bright ones). Off when the device asks for reduced motion.
- Shorter explanations: the heat and supply panels, heat verdicts, buy previews, and Welcome Back warnings were cut down to one or two short sentences.
- Balance pass 1: radiators cost 1.5x, supply line buildings (Mass Driver, Asteroid Miner, Mercury Disassembler) 1.75x, transport (Cargo Tug, Bulk Freighter) 2x. Each of those groups now has its own price rise per unit owned (`growth` in `BUILDINGS`): 1.17 for radiators, 1.16 for supply line buildings, 1.18 for transport, against 1.15 for everything else. Doublings now come at 10, 25, 50, 100, 250, 500 and 1000 owned, then another every 1000 (`MILESTONES`, `MILESTONE_EVERY`).
- Quality pass: a 6,000 random-action stress test and a click-through audit at phone, tablet, and desktop sizes found no crashes, bad numbers, or layout overflow. Fixes and additions:
  - Saves also run when the app is hidden or the page is closed (`visibilitychange`, `pagehide`), because phones often skip the on-close save.
  - The heat box no longer says "Overheating" twice.
  - Fix heat button (Cooling tab): buys the most cost-efficient radiators needed to stop overheating (`fixHeat()`).
  - Swarm view (Build tab): ring dots grow with your buildings, and the sun turns orange or red as heat rises (`SWARM_RINGS`, `renderSwarm()`).
  - 13 new achievements, 18 in total.
  - Stasis Dock, a new Dark Matter upgrade that raises the offline limit by x1.5 per level, up to about 60 hours (`offlineCap()`).
  - Space collects sunlight on desktop, phones vibrate briefly on purchase, and the buy amount is remembered.
- SAVE_VERSION is 3. v1 and v2 saves migrate.
- `tests/smoke.js` covers all of the above.

## Next
- M5: Tier 4 rivals (see DYSON_SPEC.md)
- M6: Polish and balance

## Known bugs
- Phone layout was checked with Chrome screenshots at iPhone size (390x844), not on a real iPhone. Sticky HUD and safe-area spacing need a real-device check.
- None known. The automated test passes, but M3, M4, and upgrades have not been play tested by a person in a real browser yet.
- Fonts load from Google Fonts, so the file is not fully self-contained. Offline it falls back to system fonts and still works.

## Needs balancing
Numbers come from a simple auto-buy bot that taps 4 times a second and never overheats on purpose, not from real play.

Bot results, before and after balance pass 1 (watts per second, and Dark Matter if it ascended then):

| Time | Before | After | Dark Matter before / after |
|---|---|---|---|
| 15 min | 42K | 13K | 0 / 0 |
| 30 min | 19M | 1.6M | 6 / 1 |
| 1 hour | 156M | 57M | 39 / 21 |
| 2 hours | 495M | 282M | 114 / 90 |

- The slowdown is biggest around 30 minutes and mostly gone by 2 hours. If that dip feels too harsh, soften the `growth` values.
- Transport is still not a real limit. One Bulk Freighter (15 cargo/s) covers everything the bot builds. To make it a choice, lower the freighter's `haul` or raise `cargo` in the `feed` fields.
- The bot never has more than about 110 of anything, so the new doublings at 250 and up are untested.
- The milestone change is a slowdown for anyone past 100 owned: the old list reached x128 at 400 owned, the new one reaches x32 at 400 and x128 at 1000.
- Radiators: the bot still never overheated. Real players who buy fast will.
- Upgrade costs and achievement thresholds are first guesses.
- Logistics and Ascend are visible from the start. A later pass could hide them until the player gets close.

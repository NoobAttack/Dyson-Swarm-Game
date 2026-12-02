# Dyson Swarm: Design Notes

## Pitch
An idle game where you start with one rooftop solar panel and end up harvesting a galaxy. Like AdVenture Capitalist, but the rules change as you grow. Each tier adds a new mechanic.

## Project conventions
1. Single file `index.html`, inline CSS and JS, no frameworks.
2. The game must run after every milestone. Never leave it broken.
3. Content lives in the data section. Adding content means adding data, not code.
4. All production math uses delta time.
5. Sections stay in order: data, state, engine, save, UI, main loop.
6. After each milestone, update `PROGRESS.md` (done, next, known bugs).
7. Bump `SAVE_VERSION` and add a migration if the save shape changes.
8. Run `node tests/smoke.js` after every change and add a check for anything new.

## Tier plan
| Tier | Scale | New mechanic |
|---|---|---|
| 1 Orbit | Planet | Basic buy loop (built) |
| 2 Heat | Star | Every building makes heat. Radiators are needed or output is throttled (built) |
| 3 Logistics | Star system | Supply lines: higher-tier buildings build lower-tier ones for free, limited by transport capacity (built) |
| 4 Rivals | Galaxy | Rival swarms compete for the same stars. You choose where to expand |
| Ascend | Any | Reset for Dark Matter, a permanent multiplier. Later tiers get new Dark Matter upgrades (built) |

## Milestones
- M1: Tier 1 core loop. Done.
- M2: Tier 2 heat system. Done.
- M3: Tier 3 logistics. Done.
- M4: Ascend and prestige. Done.
- M5: Tier 4 rivals.
- M6: Polish, achievements, balance.

## Ideas backlog
Not planned yet.
- Balance ratios (predator and prey): a support ratio between building types. Could shape the rivals tier. Heat already does a similar job.
- Grid placement with adjacency bonuses: needs a whole new UI and fights the simple list layout. Skipped for now.
- Managers: not needed, buildings already run on their own.
- Cloud saves: saves are local to one browser today and move between devices by hand with export and import.

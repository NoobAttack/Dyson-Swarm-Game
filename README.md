# Dyson Swarm

An idle game where you start with one solar panel and end up harvesting a star. Each tier adds a new rule instead of just bigger numbers.

**[Play it in your browser](https://noobattack.github.io/Dyson-Swarm-Game/)**

<p>
  <img src="docs/build.png" width="23%" alt="Build tab">
  <img src="docs/heat.png" width="23%" alt="Heat and cooling">
  <img src="docs/supply-lines.png" width="23%" alt="Supply lines">
  <img src="docs/welcome-back.png" width="23%" alt="Welcome back screen">
</p>

## Features

- **Build:** collect sunlight, then buy bigger and bigger machines. Output doubles at set counts.
- **Heat:** every machine makes heat. Make more than you cool and your output slows. The game shows what each purchase does before you buy.
- **Supply lines:** big machines build smaller ones for free, as long as you have enough cargo ships.
- **Ascend:** reset for Dark Matter, a permanent bonus. Spend it on upgrades, including longer offline time.
- **Offline progress:** come back to a summary of what you earned, up to 8 hours.
- **Swarm view:** watch your swarm orbit the star. It glows red when you overheat, and one tap buys the cooling to fix it.
- Upgrades, 18 achievements, phone layout, and export or import saves.

## Plan

- [x] Heat, supply lines, and Ascend
- [ ] Rival swarms that compete for the same stars
- [ ] Balance pass and more achievements

## Run it

Open `index.html`. It is one file with no build step. Saves stay in your browser.

To run the tests: `npm install jsdom`, then `node tests/smoke.js`.

More detail: [design notes](DYSON_SPEC.md) and [progress](PROGRESS.md).

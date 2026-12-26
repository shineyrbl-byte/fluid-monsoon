# Fluid Monsoon

The rain is real water. Draw walls, send it into the pond, and keep the houses dry.

**Play it: https://shineyrbl-byte.github.io/fluid-monsoon/**

![Fluid Monsoon](screenshot.png)

## How to play

Draw walls and roofs with sandbags, then press “Let it rain”. Keep every house dry and get enough water into the pond. You can go back and change the walls as often as you like. Five villages, three stars each.

## How it works

The water is up to 620 separate drops that push each other apart and stick together a little. The method is called double density relaxation, from a 2005 paper by Clavet, Beaudoin and Poulin. Because of that it fills a dam, runs over the top and finds its own level. The tests check the level on both sides of a gap, that no drop passes through a wall, and that every village has a working answer.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.

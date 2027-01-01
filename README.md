<p align="center">
  <img src="img/mark.png" alt="Tesla Tap" width="108">
</p>

<h1 align="center">Tesla Tap: the rulebook</h1>

<p align="center">Slug bug for the electric age. These are the official rules, and the commissioner's rulings.</p>

<p align="center">
  <img alt="Rulebook" src="https://img.shields.io/badge/rulebook-v1-FFD23F">
  <img alt="Plays in" src="https://img.shields.io/badge/plays%20in-North%20America-0B7A4B">
  <img alt="City lines" src="https://img.shields.io/badge/city%20lines-Kansas%20City-1E4FBF">
  <img alt="Status" src="https://img.shields.io/badge/status-beta-yellow">
</p>

Tesla Tap is slug bug for the electric age. Everyone in the car races to call a Tesla. The commissioner,
Zachary Bovard, created the game and has final say; the rules change whenever the commissioner says.

## 🧭 Start here

| You want to | Do this |
|---|---|
| Learn the game | Read on. It takes five minutes. |
| Get the app | [teslatap.org](https://teslatap.org) |
| Propose a rule or a city line | [Open "Propose a rule"](https://github.com/ZachBovard/TeslaTap-Rulebook/issues/new?template=propose-a-rule.md) |
| Dispute a ruling | [Open "Dispute a ruling"](https://github.com/ZachBovard/TeslaTap-Rulebook/issues/new?template=dispute-a-ruling.md) |
| See what the commissioner has ruled | [RULINGS.md](RULINGS.md) |
| Report something broken in the app | Write to commissioner@teslatap.org |

## 📣 The call

- Say "Tesla tap" and the color. For a Cybertruck, say the model.
- The first player to **start saying** "Tesla tap" owns the call.
- The caller gets the points and taps everyone else in the car. A tap is bragging rights as the most alert person
  in the car; the tapped players lose nothing.

## 🏁 Points

| Sighting | Where | Points |
|---|---|---|
| Any Tesla except the city's most common color | Inside the city line | 1 |
| Any Tesla, any color | Outside the city line, or within 200 m of the host's home | 1 |
| Each uncalled Tesla, called by its right color | At a Supercharger | 1 each |
| Custom Tesla: a wrap, a repaint, or a factory color with decals | Anywhere | 2 |
| Cybertruck, whatever its color | Anywhere | 3, plus 1 if custom |
| Your car's twin: same model and color as the car you are riding in | Anywhere | +1 bonus |

Custom and twin calls need no color named: "custom!" or "twin!" is the whole call.

## ✅ What counts and what doesn't

- Parked Teslas count. A Tesla on a tow truck counts.
- The car you are riding in never counts, for anyone.
- Teslas at a dealership or service center do not count. Teslas loaded on a car hauler do not count.

## 🏙️ The city line

- Inside the line, the most common Tesla color in that city does not count, and calling it is a strike.
  Every other color counts.
- Outside the line, every Tesla counts. Teslas are rare outside cities, so the rules loosen there.
- In Kansas City the line is the I-435 beltway, and the no-count color is white until the game has its own data.
  Driving on the beltway itself counts as inside.

## ⚡ Superchargers

Every car at a Supercharger is its own call. You must name the right color before anyone else, and a car already
called cannot be called again. Most disputes happen here.

## 🚨 Strikes

- A strike is calling a car that is not a Tesla, the wrong color, the wrong model, a Tesla already called on this
  drive, or the no-count color inside the city line.
- Strikes belong to the car, not the player. Taking a strike can be a strategic move.
- The car's third strike ends the game. The player who took it lost that game; the high score wins it. If the high
  score is tied, nobody wins that game.

## 🏆 Games and the match

- The drive is the match. It lasts as long as the car is on, stops included.
- After each third strike, everyone starts a new game with scores reset.
- The match is best of five: the first player to win three games takes it.
- A player can join mid-game and starts at 0.

## ⚖️ Disputes

- The commissioner's rulebook alone decides.
- A call can be challenged for a few seconds after it is made. The host rules: the call stands, the points go to
  whoever said it first, or it was a bad call and the car takes a strike.
- Every ruling is logged for the commissioner.

## 🚗 The driver

Whoever is driving plays hands-free. They shout their calls, a passenger logs them, and nobody taps the driver.

## 🔢 The numbers

Every number in the game lives in one published file, [`rules.json`](rules.json). The commissioner changes the game by changing that file; the app reads it and plays by it from the next drive, never in the middle of one. Every phone in a car plays by the host's rules.

| Rule | Value |
|---|---|
| Any Tesla | 1 point |
| Custom Tesla | 2 points |
| Cybertruck | 3 points, plus 1 if custom |
| Twin bonus | +1 |
| Strikes that end a game | 3 |
| Games to win the match | 3 (best of five) |
| Players in a car | up to 6 |
| Time to challenge a call | 5 seconds |
| Kansas City's no-count color | White |

## 🤝 How rules change

The game has one commissioner, and the rules are his call. Anyone can make the case for a change: say the rule as it is, the rule as you want it, and the argument in the car that started it. Rulings are written down in [RULINGS.md](RULINGS.md), newest first.

## ⚖️ Credits and small print

All rights reserved for now. © 2026 Zachary Bovard.

Tesla Tap is a fan-made game. It is not affiliated with, endorsed by or sponsored by Tesla, Inc. "Tesla", "Cybertruck" and "Supercharger" are trademarks of Tesla, Inc., used here only to name the cars the game is about.

Never play while driving. The driver plays hands-free, or not at all.

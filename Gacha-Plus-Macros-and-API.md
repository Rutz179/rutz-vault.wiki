# Macros & API (Plus)

Plus uses the same `game.rutzGacha` as the free module ([Macros & API](https://github.com/Rutz179/rutz-pf2e-gacha/wiki/Macros-and-API)). These calls take more in Plus:

| Call | |
|---|---|
| `offer(actors, machine, set)` | `machine`: `null` (as set in the Rules tab), `"choice"` (each player picks), `"roulette"`, `"slot"`, `"highlow"`, `"kuji"`. A game that can't be played now, such as Kuji with no board, becomes the wheel. `set`: `"forage"` (exploration finds, default) or `"loot"` (battle loot). |
| `spin(actor)` | For the wheel, the slot and High & Low (a new hand). Kuji is drawn by picking tickets in its window. |
| `openLoot({ set })` | `set`: `"loot"` (default) or `"forage"`. |
| `drawFromPool({ set, level, tier, machine, shift })` | `set`: `"loot"` (default) or `"forage"`; `machine`: a game whose own copy to use (default `"roulette"`). |
| `poolList(board, level)` | `board`: `"forage"`, `"loot"`, or one game's copy such as `"loot:slot"`. |
| `edition` | `"plus"`. |

Example — a battle-loot chance on the 777 slot for the selected tokens:
```js
const actors = canvas.tokens.controlled.map(t => t.actor).filter(a => a?.type === "character");
game.rutzGacha.offer(actors, "slot", "loot");
```

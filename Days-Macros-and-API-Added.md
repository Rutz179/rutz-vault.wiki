# Macros & API (added)

The paid module adds these to [`game.rutzDays`](https://github.com/Rutz179/rutz-pf2e-days/wiki/Macros-and-API) (its `edition` is `"plus"`).

| Call | |
|---|---|
| `journey({ name, miles, speed, terrain, hoursPerDay, oneCamp, mode, living, feedMounts })` | GM: travels as the Journey tab's **Travel** button. `terrain`: `"normal"`, `"road"`, `"difficult"`, `"greater"`; `mode`: `"foot"`, `"mount"`, `"caravan"`, `"carriage"`. |
| `travelTime({ miles, speed, terrain, hoursPerDay })` | `{ mph, perDay, hours, days, rest, hpd, nights }` without travelling. |
| `declare({ actor, minutes, label })` | Posts a time declaration for that character. |
| `askDeclare()` | Opens the **Declare time** window. |
| `declares()` | Opens the **Declarations** list. |
| `eat(actor, food)` | The character eats that food (a catalog key or an item); returns the line for chat. |
| `night(actors)` | Posts tonight's night card for those characters. |
| `events()`, `saveEvent(event)`, `deleteEvent(id)`, `upcoming(n)` | The calendar events: all of them, save one (GM), delete one (GM), the next `n`. |
| `groupCheck()` | GM: opens the group check (Rutz's HUD's own when that module is on). |
| `montage()`, `runMontage({ days, rows, living, events, rest, gmRolls })` | GM: the downtime montage window, or runs one. `rows`: `[{ actor, act, skill, task, label, patient }]`. |
| `afflictions.open(tab)`, `afflictions.apply(def)`, `afflictions.afflict(actor, def, { stage, dc })`, `afflictions.expose(actors, def, { dc, stage })` | GM: the afflictions window, the apply dialog, an affliction put on at a stage, or an exposure card with the save. `afflictions.library()` lists the library; `afflictions.parse(text)` reads a stat block. |
| `presets()`, `placePreset(...)`, `importPresets(...)`, `eventLibrary()`, `editEvent(...)` | The event presets, a preset put on a day, a pack read in, and the two windows. `eventsOn(day)` lists a day's events. |
| `clock.spend(minutes, { reason, id })`, `clock.mark(...)` | Takes time off a deadline clock (the first running one unless `id` is given) / adds an alert. |
| `weather.exposure(token)` | Where a character is for the weather: `{ level, why, travel }`, `level` one of `"out"`, `"roof"`, `"in"`, `"none"`. `weather.effects(actor)`: the weather effect it would get, or `null`. |
| `weather.forecast(day)`, `weather.askForecast()`, `weather.revealForecast()` | The latest forecast seen for a day; GM: ask for a forecast / the almanac. |

`living()` / `setLiving(patch)` read and change the living-cost choice: `{ mode, tier, lodging, meal, meals }`, `mode` one of `"off"`, `"food"`, `"inn"`, `"lifestyle"`, `"choose"`.

Hook: `rutzDaysWorked` `{ actor, act, hours, label }` — a declared activity ended (`actor` is the actor id).

More hooks: `rutzDaysEvent` `{ event, key, time, fresh }` — a calendar event came; `rutzDaysClock` `{ id, label, left, at, hidden }` — a deadline clock reached an alert.

Example — a 10-minute declaration for the selected token:
```js
const actor = canvas.tokens.controlled[0]?.actor;
if (actor) game.rutzDays.declare({ actor, minutes: 10, label: "Repair my shield" });
```

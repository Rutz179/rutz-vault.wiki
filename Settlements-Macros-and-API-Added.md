# Macros & API (added)

The paid module adds these to [`game.rutzSettlements`](https://github.com/Rutz179/rutz-pf2e-settlements/wiki/Macros-and-API) (its `edition` is `"plus"`).

| Call | |
|---|---|
| `castRows(s)` | Spellcasting services there: `[{ rank, gp, uncommonGp, longGp }]`. |
| `learnRows(s)` | Learn a Spell there: `[{ rank, gp, dc }]`. |
| `buyCasting(s, actor, { rank, tradition, uncommon, long, spell })` | The character's owner pays for a spellcasting service. |
| `learnSpell(s, actor, { rank, tradition, dc, spell })` | The character's owner rolls to learn a spell; returns the degree (0–3) or `null`. |
| `contribute(id, projectId, cp, { by, how })` | Active GM: adds progress to a project (`how`: `"work"`, `"money"`, `"gm"`). |
| `donate(id, projectId, actor, cp)` | The character's owner gives money to a project. |

Example — the party gives 50 gp to the first project where they are:
```js
const api = game.rutzSettlements;
const s = api.current();
const p = s?.projects.find(x => !x.done);
const actor = game.user.character;
if (p && actor) await api.donate(s.id, p.id, actor, 5000);
```

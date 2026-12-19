# Macros & API (Plus)

Plus uses the same `game.rutzCutin` as the free module ([Macros & API](https://github.com/Rutz179/rutz-crit-cutin/wiki/Macros-and-API)), with `edition` `"plus"` and these additions.

## Cut-ins
| Call | |
|---|---|
| `play(actorOrToken, { nat20, fumble, template })` | `fumble: true` plays the fumble cut-in. |
| `broadcast(actor, config, { nat20, fumble })` | The same, on every screen (GM). |
| `settings(tab)` | Also `"stage"`. |

## Stage
| Call | |
|---|---|
| `stageOn()` · `stageOff()` · `stageToggle()` · `isStageOn()` | RP mode (GM) |
| `stageAway(on)` | Hide or show the stage on your own screen (GM; no argument toggles) |
| `menu()` | The stage menu |
| `cast()` | Speaking rights (GM) |
| `stageLook(actor)` · `myStageLook()` | Stage picture & expressions |
| `pickBackground()` · `setBackground(src, { dim })` | Backdrop (GM) |
| `speakAs(actorId, pin = true)` · `unpin()` · `speaker()` | Who you speak as |

Example — a fumble cut-in for the selected token:
```js
game.rutzCutin.play(canvas.tokens.controlled[0], { fumble: true });
```

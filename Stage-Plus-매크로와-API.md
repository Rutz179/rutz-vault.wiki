# 매크로와 API (Plus)

Plus도 무료 모듈과 같은 `game.rutzCutin`을 씁니다([매크로와 API](https://github.com/Rutz179/rutz-crit-cutin/wiki/매크로와-API)). `edition`은 `"plus"`이고, 다음이 더 있습니다.

## 컷인
| 호출 | |
|---|---|
| `play(actorOrToken, { nat20, fumble, template })` | `fumble: true`면 대실패 컷인. |
| `broadcast(actor, config, { nat20, fumble })` | 같은 것을 모두의 화면에 (GM). |
| `settings(tab)` | `"stage"`도 됩니다. |

## 무대
| 호출 | |
|---|---|
| `stageOn()` · `stageOff()` · `stageToggle()` · `isStageOn()` | RP 모드 (GM) |
| `stageAway(on)` | 내 화면에서 무대 숨기기/보이기 (GM, 인자가 없으면 번갈아) |
| `menu()` | 연출 메뉴 |
| `cast()` | 발언권 (GM) |
| `stageLook(actor)` · `myStageLook()` | 무대 그림·표정 |
| `pickBackground()` · `setBackground(src, { dim })` | 배경 (GM) |
| `speakAs(actorId, pin = true)` · `unpin()` · `speaker()` | 누구로 말할지 |

예시 — 선택한 토큰의 대실패 컷인:
```js
game.rutzCutin.play(canvas.tokens.controlled[0], { fumble: true });
```

# 매크로와 API (Plus)

Plus도 무료 모듈과 같은 `game.rutzGacha`를 씁니다([매크로와 API](https://github.com/Rutz179/rutz-pf2e-gacha/wiki/매크로와-API)). Plus에서 더 받는 호출:

| 호출 | |
|---|---|
| `offer(actors, machine, set)` | `machine`: `null`(규칙 탭 설정대로), `"choice"`(플레이어가 고름), `"roulette"`, `"slot"`, `"highlow"`, `"kuji"`. 판이 없는 쿠지처럼 지금 할 수 없는 게임은 보물 룰렛이 됩니다. `set`: `"forage"`(탐험 루팅, 기본) 또는 `"loot"`(전투 전리품). |
| `spin(actor)` | 보물 룰렛·777 슬롯·하이 & 로우(새 패)용입니다. 쿠지는 창에서 표를 골라 뽑습니다. |
| `openLoot({ set })` | `set`: `"loot"`(기본) 또는 `"forage"`. |
| `drawFromPool({ set, level, tier, machine, shift })` | `set`: `"loot"`(기본) 또는 `"forage"`. `machine`: 그 게임의 사본을 씀(기본 `"roulette"`). |
| `poolList(board, level)` | `board`: `"forage"`, `"loot"`, 또는 게임 하나의 사본이면 `"loot:slot"`처럼. |
| `edition` | `"plus"`. |

예시 — 선택한 토큰에게 777 슬롯 전투 전리품 기회:
```js
const actors = canvas.tokens.controlled.map(t => t.actor).filter(a => a?.type === "character");
game.rutzGacha.offer(actors, "slot", "loot");
```

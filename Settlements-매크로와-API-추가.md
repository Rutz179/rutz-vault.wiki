# 매크로와 API (추가)

구매 모듈은 [`game.rutzSettlements`](https://github.com/Rutz179/rutz-pf2e-settlements/wiki/매크로와-API)에 다음을 더합니다(`edition`은 `"plus"`).

| 호출 | |
|---|---|
| `castRows(s)` | 그곳의 주문 시전 서비스: `[{ rank, gp, uncommonGp, longGp }]`. |
| `learnRows(s)` | 그곳의 주문 배우기: `[{ rank, gp, dc }]`. |
| `buyCasting(s, actor, { rank, tradition, uncommon, long, spell })` | 캐릭터 주인이 주문 시전 서비스에 돈을 냅니다. |
| `learnSpell(s, actor, { rank, tradition, dc, spell })` | 캐릭터 주인이 주문 배우기 판정을 굴립니다. 성공 단계(0–3) 또는 `null`을 돌려줍니다. |
| `contribute(id, projectId, cp, { by, how })` | 접속한 GM: 정착지의 일에 진척을 더합니다(`how`: `"work"`, `"money"`, `"gm"`). |
| `donate(id, projectId, actor, cp)` | 캐릭터 주인이 정착지의 일에 돈을 보탭니다. |

예 — 파티가 있는 곳의 첫 번째 일에 50 gp:
```js
const api = game.rutzSettlements;
const s = api.current();
const p = s?.projects.find(x => !x.done);
const actor = game.user.character;
if (p && actor) await api.donate(s.id, p.id, actor, 5000);
```

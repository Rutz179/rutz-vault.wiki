# 매크로와 API (추가)

구매 모듈은 [`game.rutzDays`](https://github.com/Rutz179/rutz-pf2e-days/wiki/매크로와-API)에 다음을 더합니다(`edition`은 `"plus"`).

| 호출 | |
|---|---|
| `journey({ name, miles, speed, terrain, hoursPerDay, oneCamp, mode, living, feedMounts })` | GM: 여정 탭의 **여정 진행** 버튼처럼 떠납니다. `terrain`: `"normal"`, `"road"`, `"difficult"`, `"greater"`. `mode`: `"foot"`, `"mount"`, `"caravan"`, `"carriage"`. |
| `travelTime({ miles, speed, terrain, hoursPerDay })` | 떠나지 않고 `{ mph, perDay, hours, days, rest, hpd, nights }`만 계산합니다. |
| `declare({ actor, minutes, label })` | 그 캐릭터의 시간 선언을 올립니다. |
| `askDeclare()` | **시간 선언** 창을 엽니다. |
| `declares()` | **시간 선언 목록**을 엽니다. |
| `eat(actor, food)` | 캐릭터가 그 음식(음식 목록의 키 또는 아이템)을 먹습니다. 채팅용 문장을 돌려줍니다. |
| `night(actors)` | 그 캐릭터들의 오늘 밤 카드를 올립니다. |
| `events()`, `saveEvent(event)`, `deleteEvent(id)`, `upcoming(n)` | 달력 일정: 전부, 하나 저장(GM), 하나 지우기(GM), 다음 `n`개. |
| `groupCheck()` | GM: 그룹 체크를 엽니다(러츠 HUD가 켜져 있으면 HUD의 것). |
| `montage()`, `runMontage({ days, rows, living, events, rest, gmRolls })` | GM: 휴식기 건너뛰기 창을 열거나 바로 진행합니다. `rows`: `[{ actor, act, skill, task, label, patient }]`. |
| `afflictions.open(tab)`, `afflictions.apply(def)`, `afflictions.afflict(actor, def, { stage, dc })`, `afflictions.expose(actors, def, { dc, stage })` | GM: 병상 관리 창, 걸기 창, 단계를 정해 바로 걸기, 내성 카드로 노출시키기. `afflictions.library()`는 목록, `afflictions.parse(text)`는 붙여 넣은 글 읽기. |
| `presets()`, `placePreset(...)`, `importPresets(...)`, `eventLibrary()`, `editEvent(...)` | 일정 프리셋, 프리셋을 날에 놓기, 묶음 가져오기, 그리고 두 창. `eventsOn(day)`는 그날의 일정. |
| `clock.spend(minutes, { reason, id })`, `clock.mark(...)` | 마감 시계에서 시간을 뺍니다(`id`가 없으면 돌아가는 첫 시계) / 알림을 더합니다. |
| `weather.exposure(token)` | 날씨 기준으로 캐릭터가 있는 곳: `{ level, why, travel }`, `level`은 `"out"`, `"roof"`, `"in"`, `"none"`. `weather.effects(actor)`: 받게 될 날씨 효과 또는 `null`. |
| `weather.forecast(day)`, `weather.askForecast()`, `weather.revealForecast()` | 그날에 대해 마지막으로 본 예보. GM: 예보 요청 / 책력으로 알려 주기. |

`living()` / `setLiving(patch)`는 생활비 방식을 읽고 바꿉니다: `{ mode, tier, lodging, meal, meals }`, `mode`는 `"off"`, `"food"`, `"inn"`, `"lifestyle"`, `"choose"` 중 하나.

훅: `rutzDaysWorked` `{ actor, act, hours, label }` — 선언한 활동이 끝났을 때(`actor`는 액터 id).

다른 훅: `rutzDaysEvent` `{ event, key, time, fresh }` — 달력 일정이 왔을 때. `rutzDaysClock` `{ id, label, left, at, hidden }` — 마감 시계가 알림 시간에 이르렀을 때.

예 — 고른 토큰의 10분 선언:
```js
const actor = canvas.tokens.controlled[0]?.actor;
if (actor) game.rutzDays.declare({ actor, minutes: 10, label: "방패 수리" });
```

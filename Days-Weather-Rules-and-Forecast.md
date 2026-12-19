# Weather rules and the forecast

*Pathfinder 2e only. In D&D 5e the weather window lists the SRD 5.2.1's notices, as in the free module; other game systems have no weather rules.*

The free module rolls [today's weather](https://github.com/Rutz179/rutz-pf2e-days/wiki/Weather) and lists what it does as notices. The paid module puts those rules on the characters, counts their time outdoors, and adds the forecast.

Turn the rules on first: weather window → **Weather rules** → **Rules as written** or **Rutz house rules**.

## Where each character is
Weather reaches a character by where they are: **Outdoors**, **Under a roof**, **Indoors** or **No weather**. The module works it out, the first that applies:
1. the GM's mark: the weather button on the token's HUD (click: auto → outdoors → roof → indoors);
2. a journey (the travelling hours are outdoors, the rest is camp under a roof);
3. a region with Foundry's *Suppress Weather* behaviour (indoors), or an overhead tile that blocks weather (*Roof tiles*);
4. the declared activity (Subsist is outdoors; Earn Income and Craft are indoors; exploration actions count as travel);
5. tonight's lodging, the token's scene, then **Where the party is** in the weather window: **By the scene**, **On the road**, **In town** or **Indoors** (for characters with no token on the scene).

## Effects on characters
With *Effects on characters* on, each party member outdoors carries one PF2e effect, **Weather**, with today's fixed penalties (Perception, ranged attacks, Speed …). It is put on and taken off by itself; deleted by hand, it stays off for the day. *Extra penalty* adds to each penalty; *Fog indoors* says how much fog comes indoors.

## Time outdoors
With *Time outdoors* on, travel and exposure are counted on the world clock. Nothing is applied by itself: the GM gets a card.
- **Weather: fatigued?**: after 4 hours of travel in bad weather or temperature. **Apply** makes them fatigued.
- **Weather damage**: temperature damage for the time spent exposed, with its dice (*Temperature damage*) and a roll button. Severe cold or heat that hits every minute is left to run as an encounter.
- A long skip of time makes one card for each character.

## The forecast
A character with **Predict Weather** spends 10 minutes outdoors and rolls Survival in secret: DC 20 (15 from high ground, 30 with poor visibility), once a day. The player presses **Predict weather** in the weather window; only the GM sees the number.
- A forecast rolls tomorrow's weather now and fixes it: that day comes with that weather.
- Critical success: weather, temperature, wind and any weather event, and +2 to Survival checks to prepare. Success: the same, but only whether an event is coming, and +1. Failure: the sky can't be read. Critical failure: a confident, wrong forecast (the GM is told the truth).
- GM: **Ask for a forecast**, **By magic** (as a success) and **Almanac** (as a critical success, no roll).
- *Forecast days* (1–3): Each day after tomorrow reads one step lower. *Forecast without the feat*: Trained in Survival may try, one step lower.
- *Custom forecast check*: Without the feat, characters may forecast with your check. Pick its skills in the weather window. Its DC: The sky's DC (20; high ground 15; poor sight 30), the party level's DC, or a fixed one.

Next: [Afflictions](Days-Afflictions)

# Plus settings

The settings Plus adds to the [gacha manager](https://github.com/Rutz179/rutz-pf2e-gacha/wiki/Settings). The rest are the same as in the free module.

## Games tab
Pick a game at the top to see its settings: the [777 slot](Gacha-Plus-777-Slot), [High & Low](Gacha-Plus-High-and-Low) and [Kuji](Gacha-Plus-Kuji) pages list each game's own. Besides *Checks* and *No check*, every game but Kuji has:

| Setting | Default | |
|---|---|---|
| Re-tries | As in Rules | **Set its own**: 0–10 for this game |
| Price | 100% | a % of the Rules tab's price, 0–300% |

### One chance, compared

<img src="https://raw.githubusercontent.com/Rutz179/rutz-pf2e-gacha/main/media/EN_12.png" alt="Games tab: the 777 slot's settings and One chance, compared for battle loot at level 5" width="696">

A table under the Games tab. It works out one whole chance (the free try + the game's re-tries) at the party's level, for exploration finds or battle loot.
- Columns: the chance of each tier or better (Uncommon+ · Rare+ · Epic+ · Legendary) and the average worth, for a careful player.
- Similar worth means the games are fair to each other.
- High & Low is played for the goal worth the most, shown next to its name (e.g. "goes for Epic"). Hover that tag to see the chance of each tier when going only for it.
- Changing the tier odds moves only the wheel and the slot. Balance High & Low with its rungs.
- Kuji has no odds once its board is made: its row shows what is left on the board.

## Rules tab

### Chances
| Setting | Default | |
|---|---|---|
| Loot after combat | Off | a check card for the PCs who fought (see [Battle loot](Gacha-Plus-Battle-Loot)) |
| Game on the card | Player's choice | or one game |

With *Player's choice* each player picks a game on the card. A game that can't be played now (Kuji with no board or no GM online) is left off; when only one game is left, it is used.

The GM's 🎁 window also has **What** (*Exploration finds* / *Battle loot*) and **Machine** (*Player's choice* or one game).

### Price
| Setting | Default | |
|---|---|---|
| Price | Auto | By level · Fixed |

- **Auto** — 40% of an average find at that level (exploration and battle apart). It shows a table for levels 1, 5, 10, 15 and 20.
- **By level** — level | exploration | battle, each row from that level up. **Fill with auto prices** is a handy start.
- **Fixed** — one price at every level.
- Write amounts like `7 sp`, `2 gp 5 sp`, `1.5 gp` or `3 pp`. A bare number is cp.
- The line below shows the price at the party's level now, for both sets.

### Results
| Setting | Default | |
|---|---|---|
| Pick any result | Off | on: click back through the pulls and take any one · off: the last result only |
| Cash out | 75% | value × this · 0 hides the Coins button |

### Item sources
Choose compendiums and item folders; *Core books only*. See [Editing odds and items](Gacha-Plus-Editing-Odds-and-Items#item-sources).

Next: [Macros & API (Plus)](Gacha-Plus-Macros-and-API)

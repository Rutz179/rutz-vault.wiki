# Editing odds and items

Gacha manager → **Rewards** tab. The [prize list](https://github.com/Rutz179/rutz-pf2e-gacha/wiki/Prizes-and-Item-Tables#prize-list) shows the result of what you set here.

<img src="https://raw.githubusercontent.com/Rutz179/rutz-pf2e-gacha/main/media/EN_01.png" alt="The Rewards tab: exploration finds or battle loot, the games it applies to, tier odds and items by tier" width="703">

- Pick the set at the top: **Exploration finds** / **Battle loot**.
- **Applies to** — *All games* (default) or one game.
  - Pick a game and press **Adjust this game** to give it its own copy of the odds and items.
  - **Back to shared** deletes the copy.
- **Tier odds** — one long bar, and a slider and a number for each tier. Common is the rest. A critical success or a failure shifts them a tier (see [Chance cards](https://github.com/Rutz179/rutz-pf2e-gacha/wiki/Chance-Cards)).
- **Items by tier** — a list for each tier tab.
  - Turn on **Use my own list**.
  - Ways to add:
    - **Fill from the built-in rules** — start from the built-in items
    - **Find equipment** — search
    - **drag** items in from a compendium or the sidebar
    - **Add coins** — set at the level you add them, then they scale with the character's level
    - **Add food**
  - For each entry:
    - a quantity
    - a **Share** — how often it comes up within its tier; 2 is twice as often as 1
    - a **Level cap +N** — nothing above the character's level + N is drawn
  - A **Value** column and the tier's value range (e.g. "Level 5: 9 gp – 12 gp"). Entries that break the tier order get a ⚠.
  - Sort by name, level, value or share (click a header).
  - **Clear** returns the tier to the built-in rules.
- In the prize list, finds from your own list are marked **List**, and each game's own copy is a scene of its own at the top.

## Item sources
Rules tab → **Item sources** → **Choose**.
- Tick compendiums and item folders, and finds come only from those.
- With nothing ticked: PF2e's equipment compendium, D&D 5e's SRD equipment, or in other systems the world's Items sidebar.
- In other systems a find's tier comes from its folder's name (*Common* … *Legendary*, or the Korean names) or its rarity field.
- In PF2e, turn off *Core books only* (on by default) to draw battle loot from every book.

Next: [Plus settings](Gacha-Plus-Settings)

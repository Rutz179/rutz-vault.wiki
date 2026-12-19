# Deadline clocks

The free module has [one deadline clock](https://github.com/Rutz179/rutz-pf2e-days/wiki/Deadline-Clock). The paid module holds up to twelve, and adds alerts and ties to checks and declarations.

## Alerts
Under each clock, **Alerts**: type a time left (`1:00`) and press **+**. When the clock reaches it:
- the message button posts a **Chat card** (a hidden clock's card goes to the GM only);
- the bolt button plays a cut-in when Rutz's Cinematic Stage is on (**Cut-in** picks whose).

## Checks and declared time
- **Per group check**: Each finished group check takes this off (0 = off).
- Time the GM lets pass for a [declaration](Days-Time-Declarations) comes off the clock like any other time. While a declaration is open, the clock's tooltip also shows what will be left after it.
- Other modules can spend time on a clock: `game.rutzDays.clock.spend(...)` (see [Macros & API](Days-Macros-and-API-Added)).

## Group check
The GM's **Group check** button in the Rutz toolkit (with Rutz's HUD on, the HUD's own group check is used and this button is not shown): pick the skills and the DC (**Party level DC** by default), and the party rolls on one card.
Critical success +2 · success +1 · failure 0 · critical failure −1. Overcome at half the people rolling (rounded up).

In D&D 5e the group check uses 5e skills and **Medium DC 15** by default. Success +1 · failure 0. Everyone rolls; the group succeeds when at least half succeed. Other game systems have no group check.

Next: [Added settings](Days-Added-Settings)

# Commands

All commands are under `/magictreasures`, or `/mt` for short.

## For everyone

- **`/mt worn`:** each piece you're wearing with its charge, uses, runes and the seconds until each spell is ready, then the totals of your element powers.
- **`/mt cutting`:** your gem cutting level, your XP, and how much more to the next level.

## For operators

These are for testing and server admin.

- **`/mt give <item>`:** give yourself a piece of jewelry by its id, for example `MT_Ring_Gold_Ruby_Great`. Part of an id lists the matches.
- **`/mt info`:** the held piece's stats and saved state.
- **`/mt hits`:** toggle a chat line for each hit you deal, showing its damage and what added to it (element damage, Strikes, critical hits), and each rune cast's boost.
- **`/mt setcutting <level>`:** set your gem cutting level (1 to 10).
- **`/mt loot`:** roll Magic Treasures loot for a vanilla drop list, to see what its table gives.

Scrolls, cut gems and recipe pages are ordinary items, so operators can also hand them out with Hytale's own give command. Their ids:

- Scrolls: `MT_Scroll_<Spell>`, for example `MT_Scroll_Greater_Healing`.
- Cut gems: `MT_Gem_<Gem>_<Cut>`, for example `MT_Gem_Ruby_Perfect`.
- Recipe pages: `MT_Recipe_Ring`, `MT_Recipe_Necklace`, `MT_Recipe_Bracer`.
- The Treasures Case: `MT_Treasures_Case`. The Gem Cutter's Kit: `MT_Gem_Cutters_Kit`.

# Runes

Hytale's core runes are cast from your ability slots. A piece of jewelry with that rune in a socket boosts the rune whenever you cast it.

## Socketing

Hold the piece of jewelry, right-click, and choose the rune (see [Working on Jewelry](Working-on-Jewelry)). The rune is used up.

- A plain piece has 1 socket, a Great piece 2.
- A piece can't hold the same rune twice.

## The boost

When you cast a rune and a worn piece holds it, the rune casts with that piece's spell boosts (see [Jewelry Stats](Jewelry-Stats)):

- **Cost** times the piece's cost boost.
- **Cooldown** times its cooldown boost.
- **Damage** times its effect boost.
- **Duration**, for runes that have one, times its duration boost.

Each boosted cast uses one of the piece's uses. It costs no charge.

If several worn pieces hold the rune, the first one in the case boosts it.

Example: a Gold Sapphire Ring (Fine cut) casts a socketed rune at cost ×0.89, cooldown ×0.92 and damage ×1.05.

`/mt hits` (operators) prints each rune cast's cost, cooldown and damage before and after the boost.

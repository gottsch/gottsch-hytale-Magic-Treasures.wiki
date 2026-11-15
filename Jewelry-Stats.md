# Jewelry Stats

A piece's stats come from its **metal**, its **style** (plain or Great) and its **gem**, with the gem scaled by its cut. Rings, necklaces and bracers of the same metal, style and gem have the same stats.

## How it adds up

| Stat | From |
|---|---|
| Charge | (metal + gem × cut) × style, to the nearest 5 |
| Uses | metal × style |
| Spell level | metal + style |
| Repairs | metal + style |
| Recharges | gem × cut, rounded |
| Rune sockets | style |
| Spell boosts | metal × gem (the gem's scaled by its cut) |

## Metals

| Metal | Charge | Uses | Spell level | Repairs | Refill time | Spell boosts |
|---|---|---|---|---|---|---|
| Copper | 25 | 75 | 4 | 1 | 10 min | Cooldown ×0.95 |
| Silver | 40 | 150 | 5 | 2 | 9 min | Cost ×0.95 |
| Gold | 50 | 150 | 6 | 2 | 8 min | Cost ×0.925, Cooldown ×0.96 |

Each metal can also roll an element power when the piece is made (see [Element Powers](Element-Powers)).

## Styles

| Style | Charge | Uses | Spell level | Repairs | Rune sockets |
|---|---|---|---|---|---|
| Plain | ×1 | ×1 | +0 | +0 | 1 |
| Great | ×1.5 | ×2 | +1 | +1 | 2 |

A Great piece is also one quality tier higher, and gets a second try at its metal's element power.

## Gems

What a **Fine** cut adds. Other cuts scale these (see below).

| Gem | Charge | Recharges | Spell boosts |
|---|---|---|---|
| Topaz | 15 | 0 | - |
| Emerald | 45 | 1 | Cost ×0.99, Cooldown ×0.99 |
| Ruby | 75 | 1 | Cost ×0.97, Cooldown ×0.97, Effect ×1.03, Range ×1.015 |
| Zephyr | 60 | 1 | Cost ×0.98, Cooldown ×0.98, Effect ×1.015 |
| Sapphire | 90 | 2 | Cost ×0.96, Cooldown ×0.96, Effect ×1.05, Range ×1.03 |
| Diamond | 90 | 2 | Cost ×0.96, Cooldown ×0.96, Effect ×1.05, Range ×1.03 |
| Voidstone | 90 | 2 | Cost ×0.96, Cooldown ×0.96, Effect ×1.05, Range ×1.03 |

For cost and cooldown, below 1 is better; for effect and range, above 1 is better.

### By cut

The cut multiplies the gem's charge and recharges, and how far each spell boost is from 1:

| Cut | Multiplier | Ruby's charge | Ruby's recharges | Ruby's effect |
|---|---|---|---|---|
| Flawed | ×0.75 | 56 | 1 | ×1.0225 |
| Fine | ×1 | 75 | 1 | ×1.03 |
| Flawless | ×1.25 | 94 | 1 | ×1.0375 |
| Perfect | ×1.5 | 112 | 2 | ×1.045 |

Recharges by cut, for each gem:

| Gem | Flawed | Fine | Flawless | Perfect |
|---|---|---|---|---|
| Topaz | 0 | 0 | 0 | 0 |
| Emerald, Ruby, Zephyr | 1 | 1 | 1 | 2 |
| Sapphire, Diamond, Voidstone | 2 | 2 | 3 | 3 |

## Charge of every piece

With a Fine cut gem. The gem's own charge is scaled by the cut, so a Perfect gem adds half as much again.

| Piece | No gem | Topaz | Emerald | Zephyr | Ruby | Sapphire, Diamond, Voidstone |
|---|---|---|---|---|---|---|
| Copper | 25 | 40 | 70 | 85 | 100 | 115 |
| Great Copper | 40 | 60 | 105 | 130 | 150 | 175 |
| Silver | 40 | 55 | 85 | 100 | 115 | 130 |
| Great Silver | 60 | 85 | 130 | 150 | 175 | 195 |
| Gold | 50 | 65 | 95 | 110 | 125 | 140 |
| Great Gold | 75 | 100 | 145 | 165 | 190 | 210 |

## Uses, spell level and repairs

| Piece | Uses | Spell level | Repairs | Rune sockets |
|---|---|---|---|---|
| Copper | 75 | 4 | 1 | 1 |
| Great Copper | 150 | 5 | 2 | 2 |
| Silver | 150 | 5 | 2 | 1 |
| Great Silver | 300 | 6 | 3 | 2 |
| Gold | 150 | 6 | 2 | 1 |
| Great Gold | 300 | 7 | 3 | 2 |

## Quality

A piece's quality (its name color) is the higher of its metal's and its gem's, one tier up for a Great piece:

- Copper and Silver: Uncommon. Gold: Rare.
- Topaz: Common. Emerald: Uncommon. Ruby and Zephyr: Rare. Sapphire, Diamond and Voidstone: Epic.

So a Great Gold Diamond Ring is Legendary.

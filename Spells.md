# Spells

Every spell, with its base numbers. A piece's metal and gem change them (see [Jewelry Stats](Jewelry-Stats)), and a piece's tooltip shows the real numbers it casts with: the total, then its base and what the metal and gem add.

<p align="center"><img src="images/mt-treasure-case-gold-ring-rune.png" alt="A Gold Ruby Ring's tooltip: its Drain spell, Fireball rune and Fire resistance" width="500"></p>

- **Level:** the piece's spell level must be at least this to take the scroll.
- **Cost:** charge taken from the piece each cast. Each cast also uses one of the piece's uses.
- **Cooldown:** seconds before the same piece can cast it again.
- **Duration:** how long a buff lasts.

Spell scrolls are found in chests and on monsters; deeper chests hold higher levels (see [Where to Find](Where-to-Find)). One spell per piece.

## Healing

Cast every second while you're hurt; not at full health.

| Spell | Level | Heals | Cost | Cooldown |
|---|---|---|---|---|
| Lesser Healing | 1 | 5 | 2 | 10 s |
| Healing | 3 | 10 | 3 | 9 s |
| Greater Healing | 5 | 15 | 4 | 8 s |

## Speed

Cast whenever ready, if not already running.

| Spell | Level | Effect | Cost | Cooldown | Duration |
|---|---|---|---|---|---|
| Speed | 2 | Run 20% faster | 4 | 120 s | 60 s |
| Greater Speed | 4 | Run 40% faster | 6 | 180 s | 120 s |

## Strength

Cast when you hit something, so it runs during a fight.

| Spell | Level | Effect | Cost | Cooldown | Duration |
|---|---|---|---|---|---|
| Quick Strength | 1 | +20% damage | 4 | 120 s | 60 s |
| Strength | 3 | +30% damage | 6 | 240 s | 180 s |
| Greater Strength | 5 | +40% damage | 10 | 300 s | 240 s |

The bonus is to melee and projectile damage.

## Cat Sight

Cast whenever ready, if not already running.

| Spell | Level | Effect | Cost | Cooldown | Duration |
|---|---|---|---|---|---|
| Cat Sight | 1 | A soft light around you, reaching about 12 blocks | 4 | 120 s | 60 s |

## Wards

Cast when you take damage of the ward's element. The hit that starts it isn't warded; the rest are, while it lasts.

| Spell | Level | Resists 40% of | Cost | Cooldown | Duration |
|---|---|---|---|---|---|
| Fire Ward | 3 | Fire | 6 | 180 s | 60 s |
| Venom Ward | 3 | Poison | 6 | 180 s | 60 s |
| Greater Ward | 5 | Fire and Poison | 10 | 240 s | 60 s |
| Frost Ward | 3 | Ice and Water | 6 | 180 s | 60 s |
| Storm Ward | 3 | Lightning and Wind | 6 | 180 s | 60 s |
| Stone Ward | 3 | Earth | 6 | 180 s | 60 s |

Frost, Storm and Stone Ward are in the mod but aren't found as loot: almost nothing in Hytale deals Ice, Lightning or Earth damage yet. They'll be added when the game has more of it.

## Weapons

Cast when you hit something. While it lasts, each of your hits adds 25% of its damage as the element, and gives a status.

| Spell | Level | Element | Status |
|---|---|---|---|
| Flame Weapon | 4 | Fire | Burn |
| Frost Weapon | 4 | Ice | Slow |
| Storm Weapon | 4 | Lightning | Stun (1.5 s), 10% of hits |
| Stone Weapon | 4 | Earth | Root (2 s), 20% of hits |
| Venom Weapon | 4 | Poison | Poison |

All five cost 8, with a 120 s cooldown and a 30 s duration. The 25% is the spell's own: the piece's effect boost raises it, so the tooltip may show more.

## Strikes

Cast when you hit something: a flat elemental hit of its own on top of yours. It doesn't scale with your weapon, so it helps fast, light weapons most.

| Spell | Level | Damage | Cost | Cooldown |
|---|---|---|---|---|
| Fire, Frost, Storm, Stone or Venom Strike | 2 | 8 | 2 | 10 s |
| Greater Fire, Frost, Storm, Stone or Venom Strike | 4 | 16 | 4 | 10 s |

Elements: Fire, Ice, Lightning, Earth, Poison. A Strike that would land on a target your hit already killed isn't cast, and waits for your next hit.

## Vampiric

Cast when you hit something while you're hurt. Drains health from what you hit, as a hit of its own, and heals you by what it drained.

| Spell | Level | Drains | Cost | Cooldown |
|---|---|---|---|---|
| Vampiric Kiss | 3 | 10 | 2 | 9 s |
| Vampiric Bite | 4 | 15 | 3 | 8 s |
| Vampiric Embrace | 6 | 20 | 4 | 7.5 s |

The drain is a set amount, whatever your weapon dealt, but no more than the target has left. It ignores resistances.

## Drain auras

Cast when a hostile mob comes in range, then run for their duration. Every 3 seconds the aura drains each of the nearest hostile mobs in range, without touching them, and heals you by the total. It drains even when you're at full health.

| Spell | Level | Drains per mob | Mobs | Range | Cost | Cooldown | Duration |
|---|---|---|---|---|---|---|---|
| Lesser Drain | 2 | 1 | 2 | 4 m | 4 | 60 s | 15 s |
| Drain | 4 | 2 | 3 | 5 m | 6 | 90 s | 21 s |
| Greater Drain | 6 | 3 | 4 | 6 m | 10 | 120 s | 30 s |

## How a piece changes a spell

The piece's metal and gem each have spell boosts, multiplied together:

- **Cost:** lower is cheaper.
- **Cooldown:** lower casts more often.
- **Effect:** healing, damage, drains and the Weapon share.
- **Duration:** how long buffs and auras last.
- **Range:** the Drain auras' range.

Example: the Vampire Lich's Ring is bone (effect ×1.25) with a Perfect ruby (effect ×1.045), so its Vampiric Embrace drains 20 × 1.25 × 1.045 = 26.1.

See [Jewelry Stats](Jewelry-Stats) for each metal's and gem's boosts.

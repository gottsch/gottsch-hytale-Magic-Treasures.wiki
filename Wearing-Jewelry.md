# Wearing Jewelry

## The Treasures Case

Jewelry casts only while it's worn, and it's worn from a **Treasures Case**:

- 2 rings
- 1 necklace
- 1 bracer

The case works from anywhere in your inventory. Hold it and right-click to open it, then put pieces on and take them off.

<p align="center"><img src="images/mt-treasure-case-gold-ring.png" alt="The Treasures Case page, with a worn Gold Ruby Ring's tooltip" width="800"></p>

Crafted at a Workbench (Tinkering) from 2 Light Leather, 1 Leather Strap and 1 Iron Bar.

Worn pieces show on your character: rings on your fingers, the necklace over your shoulders, the bracer on your wrist.

<p align="center"><img src="images/mt-player.png" alt="A player wearing a necklace, a bracer and a ring" width="490"></p>

## The worn-jewelry panel

While you wear jewelry, a small panel lists each worn piece with its charge and, for each spell, the seconds until it's ready again.

<p align="center"><img src="images/mt-hud.png" alt="The worn-jewelry panel: each worn piece's charge and spells" width="430"></p>

`/mt worn` prints the same in chat: each piece's charge, uses, spells and runes, then the totals of your worn element powers (see [Element Powers](Element-Powers)).

## Charge

Every spell cast costs **charge** from the piece that cast it. A piece with too little charge for a spell doesn't cast it.

A worn piece refills its charge on its own, from empty to full in:

| Metal | Refill time |
|---|---|
| Copper | 10 min |
| Silver | 9 min |
| Gold | 8 min |

A piece in your inventory but not worn doesn't refill. To refill a piece at once, use a crystal on it (see [Working on Jewelry](Working-on-Jewelry)).

How much charge a piece holds depends on its metal, style and gem: see [Jewelry Stats](Jewelry-Stats).

## Uses

Every cast also uses one **use**, and so does every rune cast the piece boosts (see [Runes](Runes)). When a piece runs out of uses it breaks and is gone, with a message in chat.

Repair a piece before that happens by combining it with another piece of jewelry: see [Working on Jewelry](Working-on-Jewelry).

## When spells cast

You never cast a spell yourself. Each spell has a moment it tries to cast, and it casts if it's off cooldown and the piece has the charge:

- **Every second:** Healing (if you're hurt), Speed and Cat Sight (if not already running), and the Drain auras (if a hostile mob is in range).
- **When you hit something:** Strength, the Weapon spells, the Strikes and the Vampiric spells.
- **When you take elemental damage:** a Ward of that element. The hit that starts it isn't warded.

A spell that would do nothing (Healing at full health, a Strike on a dying target) doesn't cast and costs nothing. See [Spells](Spells) for each one.

Each worn piece has its own cooldowns, so two rings with the same spell both cast.

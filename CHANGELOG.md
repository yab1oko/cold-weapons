# Changelog

## 1.5 — Minecraft 1.20.1 Forge

- Resized the cleaver, screwdriver and bottle in both hands. Adjusted 25 inventory models to fit their slots.
- The chainsaw sword and circular saw now cycle through four blade positions while powered. Both stay still when switched off.
- Reworked the circular saw's start and shutdown sounds. Switching tools no longer cuts off the shutdown sound.
- Fixed the saw user's arms briefly dropping when the server updates the charge.

## 1.4 — Minecraft 1.20.1 Forge

Everything since 1.3.

### Circular saw
- Hold right-click and the saw is held in front with both hands. The blade faces forward
- Spending charge no longer restarts that hold
- The spin does not hit through walls
- The spin sound fades with distance

### Combat
- Headshot, taser, saw, and charge numbers live in the config. Defaults match 1.3
- A melee hit plays a quiet wood, metal, or glass sound. A broken bottle shatters on its last hit
- The crowbar is no longer a pickaxe, so it does not mine. Melee weapons are tagged as swords

### Taser
- A broken wire ends the stun
- One model shake, and fewer stun particles

### Other
- Tooltips for throwing, charge tools, and the taser, in English and Russian
- One throw sound. A thrown weapon never turns into a kitchen knife
- The wooden shield still repairs with a Roleplay Materials plank. Without that mod, vanilla planks work. Other scavenged weapons stay non-repairable in the anvil
- Zombies can rarely drop junk weapons. This stays off until the config is enabled
- Optional JEI info pages for every weapon, tool, taser, and the wooden shield

## 1.3

- New mod icon.

## 1.2

The new crafts, the spear head, and recharging use **Roleplay Materials**.

### Circular Saw and Chainsaw Sword
Both tools now run on a charge. The blade texture stays still until the tool is switched on, then it animates. A blue bar above the durability bar shows the charge. A newly crafted tool starts full.

- Charge capacity is **150**.
- While the tool is running it spends **1.5 charge per second**.
- **Circular Saw** — hold right-click to spin. Let go, or run out of charge, and it stops.
- **Chainsaw Sword** — press right-click to turn the blade on or off. Off, it deals **4** attack damage. On, it deals **8**, and it keeps spending charge while you carry it.

Recharge with a **battery** from Roleplay Materials. One battery restores **100** charge. A battery used on a full tool is not consumed.

- In the inventory, right-click the battery onto the tool, or the tool onto the battery.
- In the world, hold the battery in the other hand and right-click.

Sounds: the start plays on the click that turns the tool on, then a loop plays while it runs. The circular saw also plays a stop sound when the blade spins down. If you turn the tool off or on again before a clip finishes, that clip cuts off.

### Taser
Right-click fires an electrode. It flies out of the taser, hooks onto the mob it hits, and two wires run from the taser to that hook. The wires stay for the stun, as long as you remain in range.

A hooked mob is stunned for **5 seconds**. It cannot attack or use items, it moves slowly, and it shakes. If the shot hits you, the view shakes a little as well.

- Durability is **100**. A Roleplay Materials battery refills the whole bar, so the taser can be charged again after it wears down.
- After every shot a yellow bar above durability fills for **18 seconds**. The taser cannot fire again until that bar is full.

### Wooden Shield
Crafted in the same shape as a vanilla shield. Use **planks** from Roleplay Materials, and one piece of **scrap** where the iron ingot goes:

```
plank  scrap  plank
plank  plank  plank
       plank
```

It blocks like a vanilla shield. Durability is **168**, half of a vanilla shield. Repair it with Roleplay Materials planks.

### Forged Spear
The recipe takes one **steel spear head** from Roleplay Materials, plus tape and two sticks:

```
       head
stick  tape
stick
```

### Throwing other weapons
The config button in the mods list opens the same file as `config/cold_weapons-common.toml`. Under `throwableWeapons`, list item ids you want to throw, for example `minecraft:iron_sword`.

A listed weapon throws like the kitchen knife: hold sneak, hold right-click, then release. A longer hold, up to about a second, throws harder. Right-click without sneak does what that item normally does. Knives from this mod already throw, so leave them off the list.

## 1.1
- New weapons: stone axe, stone spear, knife spear, machete, forged spear, forged mace, chainsaw sword, circular saw
- Circular saw: hold right-click to spin — continuous hitbox damage, sparks and grind sound on contact
- Crafting recipes for several weapons (including Roleplay Materials variants where needed)
- Replaced the rusty pipe model

## 1.0
- Initial release
- Apocalypse-themed melee weapons

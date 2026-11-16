![Energy](https://raw.githubusercontent.com/DrimoZ/ImmaterialStorageDrawers/main/docs/store-art/header_energy.jpg)

The **Energy Drawer** holds Forge Energy (FE) the way a Storage Drawers drawer holds items: a lot of it, in one block, in your wall.

## Crafting

| | | |
|---|---|---|
| Smooth Stone | Smooth Stone | Smooth Stone |
| Block of Redstone | Any Storage Drawers drawer | Block of Redstone |
| Smooth Stone | Smooth Stone | Smooth Stone |

## Capacity

**500,000 FE** with no upgrade. Storage Drawers' Storage Upgrades multiply it by the multipliers in *Storage Drawers'* config, and they add up across the 7 slots. Seven Netherite upgrades hold about **7.2 billion FE**. See [[Upgrades and Keys]].

Energy is counted in 64 bits, so the drawer front, Jade and The One Probe show the real total. Other mods can only be told 2,147,483,647 FE at most, which is the limit of the standard energy interface. See [[Compatibility]].

## Reading a drawer

- **The energy cube** turning in the niche: no core when empty, a faint one when low, a bright one when full. It stays visible in the dark.
- **The number** at the bottom of the front: charge and capacity.
- **The screen**: sneak + right-click with an empty hand.

## Moving energy

Any cable, machine or generator can fill it, from any side, and drain it through the same sides. Linked to a Drawer Controller, the whole wall answers through the controller: see [[Controllers]].

## Breaking it

A broken drawer keeps its charge, its upgrades and its frame in the dropped item. An empty one stacks.

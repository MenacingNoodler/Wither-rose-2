# Corrupted Players (Fabric, Minecraft 1.21.11)

## Build
Install JDK 25 (or the version in .github/workflows/build.yml), then run `./gradlew build`
(Windows: `gradlew.bat build`). The mod is `build/libs/corruptedplayers-1.0.0.jar`.
No JDK? Push this folder to a GitHub repo and download the jar from the Actions tab.

Put the jar and Fabric API in your `mods` folder.

## Use
| Action | Result |
|---|---|
| Right-click a wither rose | Summons the most recent death kit |
| Rename the rose to a player's name, right-click | Summons that player's kit |
| Sneak + right-click | Summons an undead horde |

A rose is used up (not in creative) and has a 10 second cooldown.
They only attack survival/adventure players. While held, the rose can't be planted.
Kits are recorded only for deaths that happen after the mod is installed.

- Sword: strafes, hops, attacks.
- Mace: leaps and smashes.
- Crystal (needs crystals and obsidian in the kit): places and detonates. No block damage.
- Also uses totems, golden apples and ender pearls (simplified).

Summoned gear never drops, so nothing can be duplicated.

**Valheim Achievement Tracker** is a client-side BepInEx mod that shows your achievement progress on a live web page.
Join a world, open http://localhost:8787 in a browser, and the page follows your game every second.
Install steps and options are in the [README](https://github.com/Speenah/ValheimAchievementTracker#readme).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Speenah/ValheimAchievementTracker/images/artisan-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Speenah/ValheimAchievementTracker/images/artisan-light.png" alt="The Artisan, grouped by station, with what you can craft at the nearby forge">
</picture>

## What the page shows

- **Every achievement and its requirements**, with what's done, what's left and your progress on each.
  Achievements the game fills from everything it knows, like The Carpenter, include pieces and items added by other mods, labeled with the mod's name.
- **How to get each requirement:** the recipe or build menu, the workstation and level, the materials, the creatures that drop it, and where to harvest it.
  Names link to the Valheim wiki.
- **What you can make right now:** craftable, materials ready (go to a station), or locked, and why.
  At a workstation, or with a hammer or cultivator equipped, it counts your inventory
  (and nearby chests with ValheimPlus's craft-from-chest).
- **Materials for everything left**, as one shopping list that marks what you're short of.
- **Two ways to browse:** by achievement, or by biome, to see what's left to do where you're headed.
- **Grouping and filters:** group requirements by station or category, hide what you can't craft yet, and filter the list to To do, Pinned, Done, All or Hidden.
- **Nearby stations** within 30 m, with their level, what's in their slots, and who owns them.
  On a server, cooked or forged output counts for the station's owner.
- **Recent progress**, a feed of what you just did and which achievements it moved.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Speenah/ValheimAchievementTracker/images/biome-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Speenah/ValheimAchievementTracker/images/biome-light.png" alt="The By biome view, showing what is left to do in the Plains">
</picture>

Pins, hidden achievements and filters are saved in your browser.

## Achievements blocked

If the page shows **Achievements blocked**, Valheim itself has stopped counting achievement progress for your character.
See [[Achievements blocked|Achievements-blocked]] for why, and how to fix it.

## Good to know

- The mod only reads your character's stats. It changes nothing in the game and sends nothing anywhere.
- The page is only reachable from your own PC.

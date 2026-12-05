The tracker shows **Achievements blocked** when Valheim itself has stopped counting achievement progress for your character.
The tracker only reports what the game says.

## Why

Valheim blocks achievements when any of these is true:

- The game is modded. Many mods mark the game as modded, so most modded games are blocked.
- The character has used cheat commands.
- An item in your inventory is flagged as cheated.
- The world uses cheat modifiers.

While blocked, the game still records raw stats, but achievement progress isn't counted, and it isn't added later.

## Fix

Valheim has a built-in command that turns these checks off for one character:

1. Add `-console` to Valheim's launch options (Steam: right-click Valheim, Properties, Launch options).
2. In game, press F5 to open the console.
3. Run `devcommands`.
4. Run `yesiuseddevcommandsbutiwantmyachievementsanyway 1`.

The setting is saved on the character, so you only need to do this once per character.
Turning on `devcommands` doesn't mark the character as cheated; only cheat commands do.
Run the command with `0` to turn the checks back on.
On a multiplayer server you need to be an admin to use `devcommands`.

Some mods turn the checks off too.
With one of those installed, the banner doesn't appear.

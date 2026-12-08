# Kael's Heroic Adventures — Minecraft Skin Plugin

Kael's Heroic Adventures is a lightweight Minecraft server plugin (plugin kind: Bukkit/Spigot skin resource plugin) that ships two ready-made, hand-crafted character skins — Kael the Hero and Lyra the Hope — and lets players equip them on your server with simple commands. The plugin includes pixel-art skin templates in 64x64 classic Minecraft layout (dark-brown haired, blue-eyed hero with navy tunic, leather chest armor and a blue-and-silver belt; and a gentle healer character with auburn hair, cream outfit, turquoise pendant and pale-blue cloak), a command interface for players to switch skins, permission nodes to control who may use them, and a configuration file where server owners can enable or disable individual skins and set the default skin for new players.

## Install

1. Build or download the plugin JAR file (for example `KaelsHeroicAdventures-1.0.0.jar`).
2. Copy the JAR into your server's `plugins/` folder.
3. Make sure the bundled resource assets (`assets/textures/kael_hero.svg`, `assets/textures/lyra_hope.svg`) are inside the JAR or placed in `plugins/KaelsHeroicAdventures/textures/`.
4. Restart or reload the server. The plugin creates a default `config.yml` on first start.

## Use

1. A player joins and runs `/hero skin kael` to equip the Kael the Hero skin, or `/hero skin lyra` for Lyra the Hope.
2. `/hero skin list` shows all available character skins and which ones are enabled.
3. `/hero skin reset` returns the player to their default skin.
4. Server owners edit `plugins/KaelsHeroicAdventures/config.yml` to set `default-skin`, enable or disable skins (`kael: true`, `lyra: true`) and adjust messages.
5. Permissions: `hero.use` lets players change their own skin; `hero.admin` allows reloading the configuration with `/hero reload`.

---

More Minecraft plugin projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/c2f26b5a-8a1d-445d-a6fe-3f3a8efcc066?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=c2f26b5a-8a1d-445d-a6fe-3f3a8efcc066

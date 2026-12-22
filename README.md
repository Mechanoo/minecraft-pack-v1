# Kabelnest Magic (Minecraft 1.21.1, NeoForge)

Mod pack for the Kabelnest server. Defined with [packwiz](https://packwiz.infra.link/); every mod comes from
Modrinth or CurseForge and is pinned by hash in `index.toml` / `mods/*.pw.toml`. Three small mods are our own
(`kabelnest-voice`, `kabelnest-music`, `kabelnest-keys`).

## Install in Prism Launcher (one link)

1. Prism Launcher: *Add Instance* -> *Import*.
2. Paste this link and click OK:

   ```
   https://raw.githubusercontent.com/Mechanoo/minecraft-pack-v1/main/prism/Kabelnest-Magic.zip
   ```

3. Start the instance. The first launch opens a packwiz window that downloads all mods; every later launch
   only updates what changed. Java 21 is picked by Prism automatically, memory is preset to 6 GB
   (*Edit -> Settings -> Memory* to change it). Starting needs internet (the update check runs first).

The instance runs `packwiz-installer-bootstrap.jar` v0.0.3 with `packwiz-installer.jar` v0.5.14 (both official
GitHub releases, bundled and pinned by sha256, no self-update) as pre-launch command with this pack's
`pack.toml`.

## Manual setup (if the import fails)

1. *Add Instance* -> Minecraft **1.21.1**, mod loader **NeoForge 21.1.268**.
2. Download `packwiz-installer-bootstrap.jar` from
   https://github.com/packwiz/packwiz-installer-bootstrap/releases (only from there) into the instance's
   `minecraft` folder (right-click the instance -> *Folder*, then into `minecraft`).
3. *Edit -> Settings -> Custom commands*, tick it, set **Pre-launch command** to:

   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Mechanoo/minecraft-pack-v1/main/pack.toml
   ```

4. *Edit -> Settings -> Memory*: max 6-8 GB, then start.

## Joining

Click **Join Server** in the main menu (`mc.kabelnest.de`, whitelist only, ask Mechanoo). The server is also in the
multiplayer list, with *Server Resource Packs* set to **Disabled**; keep it that way.

## Good to know

- **Voice chat**: push to talk is the default. Pick your microphone and the keys once: *Options -> Controls* (search
  "voice") and the voice chat menu. Players hear you within 48 blocks, groups work at any distance. It runs over the
  normal game connection, nobody has to open a port.
- **Far view**: Voxy shows the land far beyond the render distance, with or without shaders. The server sends it
  while you play, so the horizon fills up during the first minutes. Keep the normal render distance at 10-12.
  Off / distance: *Options -> Video Settings -> Voxy*. It needs a graphics card with OpenGL 4.6.
- **3D map**: F4 opens the land you have seen as a 3D map (middle click switches between 2D and 3D, drag with the
  middle button to turn it). M is the normal map.
- Shaders: O opens the list, Complementary Reimagined is a good start (needs a decent graphics card). The pack sets
  both Complementary packs to a fast preset; *Shader Pack Settings -> Profile* gives more quality for fewer frames.
- Fresh Animations (animated mobs and players), the Christmas interface and the Christmas chests are always active.
- Keys: the pack sets a layout without conflicts once, on the first start. Keys you changed yourself stay. All keys
  (emotes, Combat Roll, ParCool, spells, ...) are in *Options -> Controls*.

## Credits

Christmas music: Kevin MacLeod (incompetech.com), licensed under Creative Commons: By Attribution 4.0
(http://creativecommons.org/licenses/by/4.0/). Loudness adjusted, converted to Ogg Vorbis. Titles: see `CREDITS.txt`
in `mods/kabelnest-music-1.0.0.jar`.

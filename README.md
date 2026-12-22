# Kabelnest Magic (Minecraft 1.21.1, NeoForge)

Mod pack for the Kabelnest server. Defined with [packwiz](https://packwiz.infra.link/); every mod comes from
Modrinth or CurseForge and is pinned by hash in `index.toml` / `mods/*.pw.toml`.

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

- Shaders: Complementary Reimagined is included but off. *Options -> Video Settings -> Shader Packs* turns it on
  (needs a decent graphics card).
- Fresh Animations (animated mobs) is always active.
- Combat Roll has its own key, see *Options -> Controls* (searchable).

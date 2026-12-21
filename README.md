# Kabelnest Create (Minecraft 1.21.1, NeoForge)

Mod pack for the Kabelnest server. Defined with [packwiz](https://packwiz.infra.link/); every mod comes from
Modrinth or CurseForge and is pinned by hash in `index.toml` / `mods/*.pw.toml`.

## Setup in Prism Launcher (one time)

1. Prism Launcher: *Add Instance* -> Minecraft **1.21.1**, mod loader **NeoForge 21.1.268**.
2. Download `packwiz-installer-bootstrap.jar` from
   https://github.com/packwiz/packwiz-installer-bootstrap/releases (latest) and put it into the instance's
   `minecraft` folder (*Edit -> Folder*).
3. *Edit -> Settings -> Custom commands*, tick it, set **Pre-launch command** to:

   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Mechanoo/minecraft-pack-v1/main/pack.toml
   ```

4. *Edit -> Settings -> Memory*: max 6-8 GB.
5. Start. The installer downloads/updates all mods before every launch.

## Joining

Server: `mc.kabelnest.de` (whitelist only, ask Mechanoo).
Set *Server Resource Packs* to **Disabled** in the server list entry.

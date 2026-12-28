# Kabelnest Create

packwiz pack for the Kabelnest server: Minecraft 1.21.1, NeoForge 21.1.268, Create + Aeronautics.

**Install:** Prism Launcher -> Add Instance -> Import -> paste

`https://raw.githubusercontent.com/Mechanoo/minecraft-pack-v1/main/prism/Kabelnest-Create.zip`

The instance updates its mods from this pack on every start (the launch needs internet).
Memory: Instance -> Settings -> Java -> maximum memory 6144 MB for 16 GB PCs, 4096 MB for 8 GB PCs.
Quality: the first start picks low / medium / high for your PC. Change it with `/kabelnest profile <low|medium|high|auto>`
or the button in Options. Optional mods (look, sound, the building editor Axiom) are listed in the launcher window and under "Optional mods...".

Manual fallback: instance 1.21.1 + NeoForge 21.1.268, put `packwiz-installer-bootstrap.jar` into `minecraft/`,
pre-launch command `"$INST_JAVA" -jar packwiz-installer-bootstrap.jar --bootstrap-no-update https://raw.githubusercontent.com/Mechanoo/minecraft-pack-v1/main/pack.toml`.
Server list: resource packs Disabled.

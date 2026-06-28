# Troubleshooting

**Mod doesn't show up in-game**
- Make sure it's enabled in IMM and you re-merged after enabling, then relaunch fully.

**Crash on launch or when opening a station**
- Disable mods one at a time to find the culprit, then [report it](https://github.com/AgentKush/Icarus-mods/issues) with the mod name + game version.
- Re-download the latest version from [Releases](https://github.com/AgentKush/Icarus-mods/releases).

**Worked before a patch, broken now**
- Patches can rename items/recipes. Grab the latest mod version; if still broken, open a [Compatibility Issue](https://github.com/AgentKush/Icarus-mods/issues/new?template=compatibility_issue.yml).

**A PAK mod isn't applying**
- Confirm the `_P.pak` is in `...\Icarus\Content\Paks\mods\`. In multiplayer, the server and every player need the same `.pak`.

**Two mods conflict**
- If both edit the same row, load order decides the winner. Use only one mod per overlapping change.

Still stuck? [Open an issue](https://github.com/AgentKush/Icarus-mods/issues) or ask on [Discord](https://discord.gg/icarus-modding).
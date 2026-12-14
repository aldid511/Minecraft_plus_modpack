# Research Plan

## Phase 0 – Group requirements ✅ → `research/00-requirements.md`
- [x] Up to 5 players
- [x] Vanilla+ base, with the best tech, magic and adventure mods; dimension travel is a priority
- [x] Host: i7-11700F, 64 GB RAM, NVMe, RTX 3060, Windows 11
- [x] Everyone on Java Edition
- [x] Wanted: Mekanism, Tinkers' Construct (+ addons), bundled resource packs and shaders

## Phase 1 – Version landscape ✅ (first pass) → `research/01-versions.md`
- [ ] Newest Minecraft release and its version-numbering scheme
- [ ] Loader support for the newest release and the previous one or two
- [ ] Where most maintained mods actually are (Modrinth/CurseForge filters)

## Phase 2 – Loader comparison ✅ (first pass) → `research/02-loaders.md`
Compare Fabric, NeoForge, Forge and Quilt on:
- [ ] Number of quality mods for the target version
- [ ] Performance mods (client rendering, server ticking)
- [ ] Availability of key content mods for our playstyle
- [ ] Server stability and tooling
- [ ] Ecosystem momentum (growing or shrinking)
Output: comparison table and a recommendation.

## Phase 3 – Mod discovery → `research/03-mods.md`
Categories: performance, QoL, worldgen/structures, main content, multiplayer/social, server admin.
For each mod: version/loader support, client/server/both, dependencies, maintenance status, known conflicts.

## Phase 4 – Home hosting → `research/04-hosting.md`
- [ ] RAM/CPU needed for player count and pack size
- [ ] Connection method: port forwarding vs playit.gg vs Tailscale (security tradeoffs)
- [ ] Server software, JVM flags, automatic backups, whitelist

## Phase 5 – Distribution → `research/05-distribution.md`
- [ ] Launcher for friends: Modrinth App, Prism Launcher, CurseForge app
- [ ] Pack format: packwiz (text manifests in git) vs alternatives
- [ ] Update and versioning workflow

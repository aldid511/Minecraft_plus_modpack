# Research Plan

## Phase 0 – Group requirements (input needed)
- [ ] How many players, and how many online at once
- [ ] Playstyle: vanilla+, tech/automation, magic, adventure/exploration, or kitchen sink
- [ ] Host PC specs (CPU, RAM) and rough specs of friends' PCs
- [ ] Everyone on Java Edition? (mods are Java-only)
- [ ] Must-have mods anyone already wants

## Phase 1 – Version landscape → `research/01-versions.md`
- [ ] Newest Minecraft release and its version-numbering scheme
- [ ] Loader support for the newest release and the previous one or two
- [ ] Where most maintained mods actually are (Modrinth/CurseForge filters)

## Phase 2 – Loader comparison → `research/02-loaders.md`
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

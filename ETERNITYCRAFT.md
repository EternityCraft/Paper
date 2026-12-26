# EternityCraft Paper

Our own Paper for the EternityCraft network: PaperMC/Paper plus the few changes we need. `main` is Paper's `main`
with our commits on top.

## How it stays up to date

The workflow `EternityCraft Build` (`.github/workflows/eternitycraft.yml`):

- merges new commits of PaperMC/Paper `main` into our `main` every night at 03:00 UTC,
- builds the paperclip jar after every merge, every push of our own changes and every manual "Run workflow",
- publishes the jar as a GitHub release, tag `<Minecraft version>-ec<build>` (e.g. `26.4.1-ec12`), file
  `eternitycraft-<tag>.jar`. The release notes list our changes on top of Paper.

The server calls itself **EternityCraft** (`/version`, F3, console): "This server is running EternityCraft version
26.4.1-12-<commit>". Only the brand name changed: the brand id stays `papermc:paper` and all packages stay Paper's, so
plugins still see a Paper server. The update check counts our newer releases for the same Minecraft version.

The nightly merge needs the repository secret `SYNC_TOKEN` (a fine-grained token with Contents and Workflows
read/write on this repo): GitHub refuses a push that changes workflow files with the default token, and Paper changes
its workflows now and then.

## Older Minecraft versions

`main` follows Paper, so it moves to every new Minecraft version as soon as Paper does. When the network has to stay
on an older version, that version gets a branch `ver/<Minecraft version>`: the last Paper commit of that version with
our commits on top. `ver/26.4` uses Paper `e31a9a890` as its base and includes the 12 upstream commits
after the 26.4.1 version bump through `54df8c553`. Data conversion stops at 26.4 (5136). Paper #14623 replaces
our custom generator workaround and honours `shouldGenerateNoise()` in the terrain builder.

Nothing is merged into such a branch. A push to it, or "Run workflow" with that branch selected, builds it and
publishes a release with its own Minecraft version in the tag (e.g. `26.4-ec3`). Build numbers are shared by all
branches. A change we need on both goes to `main` first and is then cherry-picked.

Paper's own workflows are switched off in this repository (Actions → the workflow → "Disable workflow"); they need
Paper's runners and secrets. Don't delete their files, that would only cause merge conflicts.

## Making a change

Keep every change as small as possible, so merges of Paper stay painless. Mark changed lines with
`// EternityCraft - <why>` (like Paper's `// Paper - ...`), so they are easy to find.

- **Small change to Minecraft code** (like the worldgen fix): edit the matching patch file in
  `paper-server/patches/sources/...` directly. A change inside a `+` line doesn't change the hunk's line counts.
- **Bigger change**: `./gradlew applyPatches`, change the code in `paper-server/src/minecraft/java`, commit it in that
  inner git repo, then `./gradlew rebuildPatches` and commit the changed patch files here. See Paper's
  `CONTRIBUTING.md`.
- **Change to Paper's own code** (`paper-server/src/main`, `paper-api`): edit and commit it normally.

Build locally: `./gradlew applyPatches createPaperclipJar`, the jar lands in `paper-server/build/libs/`.

Each change is one commit that says what it does and why, with a link to the Paper issue if there is one.

## When a merge conflicts

The workflow opens an issue. Then by hand:

```
git remote add upstream https://github.com/PaperMC/Paper.git   # once
git fetch upstream
git merge upstream/main
# resolve, then build once locally: ./gradlew applyPatches createPaperclipJar
git push
```

If Paper fixed the same thing itself, take Paper's version and drop our change.

## Our changes

| Change | Why | Remove when |
|---|---|---|
| Brand name EternityCraft (`paper-server/build.gradle.kts`, `Brand-Name`) | Our own name in `/version`, F3 and the console | never |
| Update check against our releases (`PaperVersionFetcher.java`) | Paper's check compared our build numbers with Paper's and printed wrong "builds behind" messages | never |
| Structure search checks the seed before reading chunks (`0036-Check-structure-placement-by-seed-before-reading-chu.patch`) | Opening a chest with a treasure map read up to 10,000 chunks on the main thread and froze the server for about 5 s. Same results, about 10x faster for buried treasures | Paper does the same check first |
| Entities are looked up by type (`0037-Look-up-entities-by-type.patch`) | Datapacks search with `@e[type=…]` all the time, and each search went through every entity of the world. Now only entities of that type (or type tag) are visited, and `tag=` is checked before everything else. Same results, but the order without `sort=` can differ | Paper looks entities up by type itself |

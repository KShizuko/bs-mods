# Beat Saber Mods 1.44.1

A mirror of Beat Saber mods whose current versions for **Beat Saber 1.44.1** (PC) are available on
GitHub but not on [BeatMods](https://beatmods.com), and therefore can't be installed from the mod list
in [BSManager](https://github.com/KShizuko/bs-manager). It exists for convenience, to have them in one place.

The files are unmodified copies of the authors' files. Nothing is built or changed here. Each file is
pinned by its SHA-256 in [mods.json](mods.json).

## Mods

| Mod | Version | Original | Licence |
|---|---|---|---|
| CustomJSONData | 2.7.1 | [Aeroluna/CustomJSONData v2.7.1](https://github.com/Aeroluna/CustomJSONData/releases/tag/v2.7.1) | MIT |
| Heck | 1.8.4 | [Aeroluna/Heck v2026-11-25](https://github.com/Aeroluna/Heck/releases/tag/v2026-11-25) | MIT |
| Chroma | 2.9.23 | [Aeroluna/Heck v2026-11-25](https://github.com/Aeroluna/Heck/releases/tag/v2026-11-25) | MIT |
| NoodleExtensions | 1.7.22 | [Aeroluna/Heck v2026-11-25](https://github.com/Aeroluna/Heck/releases/tag/v2026-11-25) | MIT |
| BeatLeader | 0.10.666 | [BeatLeader/beatleader-mod v0.10.666](https://github.com/BeatLeader/beatleader-mod/releases/tag/v0.10.666) | MIT; bundled libraries: see below |
| PlaylistManager | 1.7.3, **unreleased test build** | [rithik-b/PlaylistManager, build of c92537c4](https://github.com/rithik-b/PlaylistManager/actions/runs/50717486916) | GPL-3.0 |

| File | SHA-256 |
|---|---|
| `CustomJSONData-2.7.1+1.44.1-bs1.44.1-a7e346a.zip` | `9bc84c9fa926654eae95de80d6c9d3fc2b892f5e929085e7ac049d344fa864c1` |
| `Heck-1.8.4+1.44.1-bs1.44.1-4716c4d.zip` | `d185ff7e255b612b61d309540a166522fc1df1b7f8dfc2addec9bc514fbbdd8c` |
| `Chroma-2.9.23+1.44.1-bs1.44.1-4716c4d.zip` | `9259c201dcc33b8c8fee8ad8df848c0b2eae9d2330ad24b22076be4259623140` |
| `NoodleExtensions-1.7.22+1.44.1-bs1.44.1-4716c4d.zip` | `d97fd3098ab37d14485d6c223423c9561780c1feb1710c85755c2b8ef1759f51` |
| `BeatLeader-0.10.666-1.42.0-1.44.1.zip` | `918ee8d89ddfa89e73f9ec59872a63a95dd80c0af61c69b7dec6a6ed54c4d981` |
| `PlaylistManager-v1.7.3+bs.1.41.1.git.sha.c92537c42e2145cb3ce504b80d242ac59e10962e.zip` | `7af5c8b1bdd447b40dcc7016f17b8d25a804ac4eea782bf55986eb973207216e` |

PlaylistManager has no official release for this game version yet. The file is an unreleased test build for
1.41.1 from the project's own public build. The original expires on 2027-03-21.

### Libraries in BeatLeader's zip

| Library | Source | Licence |
|---|---|---|
| LeaderboardCore 1.7.0 | [BeatLeader/LeaderboardCore](https://github.com/BeatLeader/LeaderboardCore/tree/fde76eee68925f95786bc6aa51c7ead43c1fa9d7) | GPL-3.0 |
| ModifiersCore 1.0.0 | [BeatLeader/modifiers-core](https://github.com/BeatLeader/modifiers-core) | none stated |
| Reactive 1.0.0 | [reactive-platform/reactive-mono](https://github.com/reactive-platform/reactive-mono) | none stated for this version |
| Yoga 3.2.1 | [reactive-platform/yoga-binding](https://github.com/reactive-platform/yoga-binding), [facebook/yoga](https://github.com/facebook/yoga) | binding: none stated; Yoga: MIT |

"None stated" means that no explicit permission to redistribute was found.

## Not mirrored: available on BeatMods

These mods are part of the same setup, but BeatMods has them for 1.44.1 (as of 2026-12-22), so BSManager
installs them from its mod list and there is no need for a copy here:

| Mod | Version | What it's for |
|---|---|---|
| BSIPA | 4.3.8 | mod loader |
| SongCore | 3.16.0 | custom songs |
| SiraUtil, BSML | 3.3.1, 1.14.1 | libraries most mods need |
| BetterSongSearch | 0.8.2 | finding and downloading songs in the game |
| BetterSongList | 0.4.3 | sorting, filtering and deleting songs in the game |
| Counters+ | 2.3.12 | counters during a song |
| SiraLocalizer (optional) | 2.1.0 | translations, and a font for Japanese song titles |
| BS Utils | 1.14.3 | library, needed by BeatLeader |
| System.IO.Compression, System.IO.Compression.FileSystem | 4.6.57, 4.7.3056 | libraries, needed by BeatLeader |
| BeatSaberPlaylistsLib, BeatSaverSharp | 1.7.2, 3.4.5 | libraries, needed by PlaylistManager |

BSManager adds the libraries these need in turn.

## Install

1. In BSManager, install BSIPA and the mods these need from its mod list: SongCore, SiraUtil and BSML, for
   BeatLeader also BS Utils, System.IO.Compression and System.IO.Compression.FileSystem, and for
   PlaylistManager also BeatSaberPlaylistsLib and BeatSaverSharp. BSIPA doesn't load a mod whose
   dependencies are missing.
2. Download the zips from the [release page](../../releases/latest) and compare their SHA-256 with the
   table above: `sha256sum <file>` on Linux, `Get-FileHash <file>` in PowerShell.
3. Drop the zips into BSManager's **Mods** tab without unpacking them, then start the game once.

Chroma and NoodleExtensions need Heck, and all three need CustomJSONData. BSManager doesn't show these mods
as installed, except LeaderboardCore from BeatLeader's zip; BeatLeader stops working if that is uninstalled.
Don't select CustomJSONData, Reactive or Yoga in its mod list afterwards: BeatMods has other builds of them,
which would overwrite files from these zips.

## How a mirror release is made

A push to `master` runs [mirror.yml](.github/workflows/mirror.yml). It downloads every pinned file from its
original source, stops if one doesn't match its SHA-256, and publishes the files with their licences. A
published release isn't changed afterwards, except to remove a file at its author's request.

The checksums show that a file is the one that was pinned. They say nothing about what a mod does, being listed
here is not a security statement, and the original files have no build attestations.

A new version is mirrored by changing its entry in `mods.json` and in the tables above, updating its files in
`licenses/`, and raising `release` in `mods.json`. Mods are removed once BeatMods offers a current version for
this game version.

## About

The mods and libraries belong to their authors; the stated licences are in [licenses](licenses). A file is
removed if its author asks for it: open an issue. Report problems with a mod to its author. This is an
unofficial project, not affiliated with the mod authors, BeatMods or Beat Games.

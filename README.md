# Mjolnir & Muninn Studios builds

Downloadable builds of games from Mjolnir & Muninn Studios, the creative studio of Blauer Hund Holdings, LLC. These are early, in development builds. Expect rough edges.

## Download Hephaestus

A superhero roguelite deckbuilder, for Android, Windows and Mac.

| Build | What it is | Get it |
| --- | --- | --- |
| **Test** | The newest work, updated often. Playtesters, start here. | [Latest test build](https://github.com/Kelevrust/MnM/releases/tag/hephaestus-test) |
| **Main** | The release build: older, steadier. | [Latest main build](https://github.com/Kelevrust/MnM/releases/latest) |

Open the build's page and pick your file under **Assets** at the bottom: the `.apk` for Android, `-windows.zip` for a PC, `-mac.zip` for a Mac. Each page says how to install it. The two install side by side on Android, as "Hephaestus" and "Hephaestus Test".

GitHub's sidebar shows only the Main build as "Latest", because the test build is marked pre-release. Every build is under [Releases](https://github.com/Kelevrust/MnM/releases). The studio page links them too: https://www.blauerhundholdings.com/studio

## How a game publishes here

Each game's own repository builds and publishes its builds here; nothing in this repository builds them.

- **Main builds:** a release for each build, kept, tagged `<game>-main-v<version>` and titled "<Game> v<version> (Main)".
- **Test builds:** one release a game, tagged `<game>-test`, marked pre-release and titled "<Game> Test v<version> (latest test build)". Each new test build replaces its files: the new ones go up, the manifest names them, then the old ones are deleted.
- **A manifest:** `<game>/manifest.json` on `main` names each channel's newest build, with every file's address, exact size and SHA-256, so a game can check for its updates and verify what it downloads.
- **Licenses:** every release carries a `LICENSES.txt` for what its build ships.

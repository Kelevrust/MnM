# Mjolnir & Muninn Studios builds

Downloadable builds of games from Mjolnir & Muninn Studios, the creative studio of Blauer Hund Holdings, LLC.

Builds live under [Releases](https://github.com/Kelevrust/MnM/releases). The studio page links them: https://www.blauerhundholdings.com/studio

These are early, in development builds. Expect rough edges.

## Games

- **Hephaestus**, a superhero roguelite deckbuilder: [the latest test build](https://github.com/Kelevrust/MnM/releases/tag/hephaestus-test) for Android, Windows and Mac. Main builds come as releases of their own, tagged `hephaestus-main-v<version>`.

## How a game publishes here

Each game's own repository builds and publishes its builds here; nothing in this repository builds them.

- **Main builds:** a release for each build, kept, tagged `<game>-main-v<version>` and titled "<Game> v<version> (Main)".
- **Test builds:** one release a game, tagged `<game>-test`, marked pre-release and titled "<Game> Test v<version> (latest test build)". Each new test build replaces its files: the new ones go up, the manifest names them, then the old ones are deleted.
- **A manifest:** `<game>/manifest.json` on `main` names each channel's newest build, with every file's address, exact size and SHA-256, so a game can check for its updates and verify what it downloads.
- **Licenses:** every release carries a `LICENSES.txt` for what its build ships.

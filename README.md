# Mjolnir & Muninn Studios builds

Downloadable builds of games from Mjolnir & Muninn Studios, the creative studio of Blauer Hund Holdings, LLC. These are early, in development builds. Expect rough edges.

Every build is under [Releases](https://github.com/Kelevrust/MnM/releases). GitHub's sidebar there shows only the newest Main build as "Latest", since a test build is a pre-release: the newest test build is below. The studio page links them too: https://www.blauerhundholdings.com/studio

<!-- hephaestus:downloads start: written by Hephaestus's tools/phone/mnm.mjs at each publish; edit there, not here -->
## Download Hephaestus

A superhero roguelite deckbuilder, for Android, Windows and Mac.

### Test build v0.1.434, 2026-12-15

The newest work, replaced with every test build. Playtesters, start here.

- **Android:** [hephaestus-test-434-1e00118.apk](https://github.com/Kelevrust/MnM/releases/download/hephaestus-test-v0.1.434/hephaestus-test-434-1e00118.apk) (107 MB). It installs as "Hephaestus Test", beside the Main app.
- **Windows PC (x64):** [hephaestus-test-434-1e00118-windows.zip](https://github.com/Kelevrust/MnM/releases/download/hephaestus-test-v0.1.434/hephaestus-test-434-1e00118-windows.zip) (81 MB).
- **Mac (Apple silicon or Intel):** [hephaestus-test-434-1e00118-mac.zip](https://github.com/Kelevrust/MnM/releases/download/hephaestus-test-v0.1.434/hephaestus-test-434-1e00118-mac.zip) (132 MB).
- [Its release page](https://github.com/Kelevrust/MnM/releases/tag/hephaestus-test-v0.1.434): what's in it, and its licenses.

### Main build v0.1.46, 2026-12-13

The release build: steadier, and older.

- **Android:** [hephaestus-main-46-f42488e.apk](https://github.com/Kelevrust/MnM/releases/download/hephaestus-main-v0.1.46/hephaestus-main-46-f42488e.apk) (105 MB). It installs as "Hephaestus".
- **Windows PC (x64):** [hephaestus-main-46-f42488e-windows.zip](https://github.com/Kelevrust/MnM/releases/download/hephaestus-main-v0.1.46/hephaestus-main-46-f42488e-windows.zip) (79 MB).
- **Mac (Apple silicon or Intel):** [hephaestus-main-46-f42488e-mac.zip](https://github.com/Kelevrust/MnM/releases/download/hephaestus-main-v0.1.46/hephaestus-main-46-f42488e-mac.zip) (130 MB).
- [Its release page](https://github.com/Kelevrust/MnM/releases/tag/hephaestus-main-v0.1.46): what's in it, and its licenses.

### How to install

- **Android:** download the APK on the phone and open it. Android asks once to allow installs from your browser or files app, and Google Play Protect may say it hasn't seen the app before: let it scan the app, then install.
- **Windows:** unzip it, open the folder and run `Hephaestus.exe`. If Windows says it protected your PC, choose **More info**, then **Run anyway**.
- **Mac:** unzip it and open the app. The first time, macOS won't open it: in **System Settings**, **Privacy & Security**, choose **Open Anyway**.

This game sends anonymous run data so we can improve it: your hero, your cards and how each fight went. Nothing that says who you are. SEND RUN DATA in SETTINGS turns it off.
<!-- hephaestus:downloads end -->

## How a game publishes here

Each game's own repository builds and publishes its builds here; nothing in this repository builds them.

- **Main builds:** a release for each build, kept, tagged `<game>-main-v<version>` and titled "<Game> v<version> (Main)".
- **Test builds:** one release a game, tagged `<game>-test`, marked pre-release and titled "<Game> Test v<version> (latest test build)". Each new test build replaces its files: the new ones go up, the manifest names them, then the old ones are deleted.
- **A manifest:** `<game>/manifest.json` on `main` names each channel's newest build, with every file's address, exact size and SHA-256, so a game can check for its updates and verify what it downloads.
- **Licenses:** every release carries a `LICENSES.txt` for what its build ships.
- **This README:** each game's publish writes its downloads above, between two markers: each channel's newest build by number, with its files linked.

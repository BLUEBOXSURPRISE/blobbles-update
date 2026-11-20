# Blobbles 3D: game updates

The Blobbles 3D desktop app (Mac, Windows, Linux) checks this repo's releases when it opens. If there's a newer **game-vX.Y.Z** release than the game it has, it downloads that release's files, checks each one against `manifest.json` (size and sha256), and plays it. The app itself is never replaced.

Releases are made by `desktop/publish-game.js` in the game's (private) source repo. Players don't need to download anything here: get the game at https://megahonk.itch.io/blobbles

# Blobbles 3D: game updates

The Blobbles 3D desktop app (Mac, Windows, Linux) checks this repo's releases when it opens. If there's a newer **game-vX.Y.Z** release than the game it has, it downloads that release's files, checks each one against `manifest.json` (size and sha256), and plays it. The app itself is never replaced.

Releases are made by `desktop/publish-game.js` in the game's (private) source repo. Players don't need to download anything here: get the game at https://megahonk.itch.io/blobbles

## Events

`events.json` is the list of events that are on in the game (the Town, the Town Hall, limited blobbles). Edit it here and games pick it up within about 15 minutes, with no new version needed.

- `from` / `to`: `"12-01"` (every year) or `"2027-03-20"` (just once). Both days are included.
- `"on": true` or `"on": false` turns an event on or off whatever the date.
- `id`: `christmas`, `winter` and `evolution` control the game's own events, so keep those as they are. A new event can have any id made of small letters and numbers: it shows up on the boards and the Town Crier shouts it.
- Every event needs `id`, `icon`, `name`, `when` and `text`. An event that isn't in the list is off. If the file has a mistake in it, games keep the list they had.

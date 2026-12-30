# Football toy updates

This repository only holds update information for a homemade football scoreboard toy. The toy checks it once a day over Wi-Fi.

| File | For |
|---|---|
| `screen-board.json` | The toy with a screen |
| `practice-board.json` | The practice board without a screen |

Each file says:
- `version`: the newest version
- `link`: where to download it (empty when there is nothing to download)
- `md5`: a fingerprint, so a damaged download is never installed
- `notes`: what changed

The toy always asks before it installs anything.

# Castle Appraiser 2.0

[cydvicious.com/castle-app-2](https://cydvicious.com/castle-app-2/)

## Credits

Huge thanks and kudos to **Mitch Hymel**, who created the original [Castle Appraiser](https://github.com/mitchhymel/CastleAppraiser). This project builds on that work.

2.0 Enhancements: 
- UI Redesign
- Easy reorder and add of players and maps.
- Support Landscape and Portrait Camera Captures
- Castle Framing to improve ML look ups
- Added Categorization of Tile selection
- Easier search to find and replace mis-matched tiles or missing tiles.
- Scoring Results with Breakdown

An fork of the unofficial companion app for [Between Two Castles of Mad King Ludwig](https://stonemaiergames.com/games/between-two-castles) from [Stonemaier Games](https://stonemaiergames.com/) .This is not an official Stonemaier Games product. I do not own any of the art used to represent the game tiles. We are not affiliated with Stonemaier Games.

The original app has the following features:
- Score castles quickly by taking a picture!
- Build castles with an intuitive UI!
- View score breakdown by tile!
- View the score like a game score card!
- Keep track of all your castles!
- Keep track of all your games!

# Downloading the latest release
The latest "official" release can be found under [Releases](https://github.com/CYDVici0us/CastleAppraiser/releases)

However, every push to main creates a release apk, so the true most recent build is available as an artifact from the most recent [workflow run here](https://github.com/CYDVici0us/CastleAppraiser/actions)

# Useful commands for developing

Update mobx flutter packages pub run build_runner build

set up watch flutter packages pub run build_runner watch

start clean flutter packages pub run build_runner watch --delete-conflicting-outputs

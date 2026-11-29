# Squeak or Leap - big update

## Upload these to your GitHub repo (paulopoig/squeak-or-leap)
Replace/add in the repo root: `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `icon-180.png`, `icon-maskable-512.png`.
(The file name must be lowercase `index.html`.)

## Two lines to fill in (near the top of the script in index.html)
```
var API_URL='';   // paste your Squeak or Leap Apps Script /exec URL
var GAME_URL='';  // https://paulopoig.github.io/squeak-or-leap/
```
Until API_URL is filled, the game uses a local demo leaderboard.

## Update the server (needed for mission bonus + department board)
1. Open the Squeak or Leap Apps Script project, replace Code.gs with the new Code.gs.
2. Deploy > Manage deployments > pencil > Version: New version > Deploy. The /exec URL stays the same.

## What's new
- END GAME & SAVE SCORE in the pause menu (two taps; the score is kept)
- Auto full screen on the first tap + FULL button, INSTALL AS AN APP button under START
- App icon (option 1 for now), manifest + offline service worker
- Tutorial (free, no token, saves nothing; offered to first-time players; also from the menu). Practice mode afterwards
- Power Squeak: after a jump, keep making sound to glide (tap mode: hold in the air)
- Sleeping cat zones: stay quiet and walk past for +50 (no jumping, no shouting)
- Giant cat boss: shout (or tap fast) to scare it away
- Santa's sleigh drops gifts: shield, slow motion, cheese magnet, cheese rain
- Xmas Rush: 12 seconds of double cheese
- Cheese combo multiplier
- Mouse outfits (Santa hat, elf hat, reindeer antlers, no hat) unlocked by badges
- 3 daily missions + 9 badges (mission points are added to the score, capped at 1500 per game on the server)
- Department leaderboard (average of each department's best scores)
- Ghost of your best run

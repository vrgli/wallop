# Wallop — a VRG game

Bitcoin throws the punch. A sixty-second fight every minute: pick the rounds, pick the battle, win teeth.

**Play it free:** https://play.vrg.li/play/wallop/

Free to copy, remix and republish under [LICENSE.md](LICENSE.md). The one condition: keep a
visible "A VRG game" credit linking to https://play.vrg.li.

## Fork it

1. Click **Fork** at the top of this page (or download the ZIP from the green **Code** button).
2. Clone your fork: `git clone https://github.com/<you>/wallop.git`
3. Open `game/index.html` from any static server, for example
   `cd wallop/game && python3 -m http.server 8000`, then visit http://localhost:8000.

## What is in here

- `game/` is the browser client: plain HTML, CSS and JavaScript, nothing to build.
- The price feed is a seeded simulation (`game/js/engine.js`); a real one needs a server that settles rounds on a live BTC price.

## Inside the Play site and on its own

On https://play.vrg.li the game runs fully inside the Play site, which adds a few shared
scripts from the site root (`/vg.js` play statistics, `/nick.js` player name, `/env.js`)
plus sign-in, saved progress and the leaderboard. Standalone, the game works without them: those
requests simply 404 and the game skips them.

More VRG games: https://github.com/vrgli/games

## Follow VRG

New games and updates are announced on the shared VRG channels: [Telegram](https://play.vrg.li/telegram) · [Bluesky](https://play.vrg.li/bluesky) · [Mastodon](https://play.vrg.li/mastodon).

# titan-media

Titan Reliquary's large media, served to the app from the same site address (`https://jpavia10.github.io/titan-media/`),
so the app's own site stays small (GitHub Pages stops publishing a site over 1 GB).

- `art/splash/` — the 1080p opening films (`splash.js`, `next/app.js`)
- `audio/music/` — recorded public-domain / CC music (`wings/music-recorded.js`, `js/playlist.js`; credits in `audio/music/CREDITS.md`)
- `audio/score/` — each theme's licensed songs and stingers (`wings/score.js`; credits in `audio/score/CREDITS.md`)

The app (`jpavia10/titan-reliquary`) reads these from `/titan-media/` on the live site and from its own folders when run locally.
Moved here on 5 Dec 2026 (owner: "move what you want on media repo"). Add new films, music and score files here, not to the app.

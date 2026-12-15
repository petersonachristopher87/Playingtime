# Playing time rotation

A one-page app for youth basketball coaches that gives every player equal playing time.

- **Rosters**: save teams and players (kept in the browser, and in your account on the hosted page).
- **Game**: check off who showed up (5–12+). The chart (8 periods by default, 4, 6, 8, 10 or 12, set per team on the Rosters tab; 5 on the floor) builds itself.
  Step through the periods to see who's on the floor and who subs in and out next.
- **Patterns**: 6–10 players use the league's paper rotation chart exactly. 11+ players get spots handed out
  in turn: nobody plays back-to-back periods, and playing time differs by at most one period.
- **Fairness across games**: the top rows get any extra period, so use "Rotate order for next game".
- **Share roster** (Rosters tab, next to New team): opens the share sheet with a link that carries the whole team; the other coach taps "Add to my teams". "Got a team code?" is the backup.
- **Share link to this plan** (Game tab): a link to a read-only view of that game's plan, where anyone can step through the periods.

## Use it as a phone app

The app lives at https://petersonachristopher87.github.io/Playingtime/ (capital P). Once the site is on GitHub Pages, open it in Safari (iPhone) or Chrome (Android) and choose
**Add to Home Screen** / **Install app**. It opens full screen and works offline.

On this version, rosters are saved on each phone, and "Share link to this plan" puts the lineup
inside the link, so anyone can open it in any browser with no account. The link is a snapshot:
change the lineup and send it again.

No build step: `index.html`, `manifest.webmanifest`, `sw.js` and `icons/` are the whole app.

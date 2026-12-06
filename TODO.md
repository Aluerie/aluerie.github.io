# 📝 TODO

## 🗄️ Shelved: live info on hover

Taken out to keep the page simple. The last version with all of it is commit `37d2d63`: `js/status.js`, the `.now-playing` style in `css/style.css`, and the stats workflow (`.github/workflows/github-stats.yml` with `.github/scripts/github_stats.py` and `spotify_playlist.py`, which force-pushed `github.json` and `playlist.json` to a `stats` branch). To look at it again:

```sh
git show 37d2d63:js/status.js
```

What it did:

- Hovering (or tabbing to) a link button showed a phone-style notification with live info, using the toast system in `js/eggs.js`:
  - **Twitch:** live/offline, uptime, title, game and follower count, via [DecAPI](https://decapi.me/).
  - **YouTube:** latest video with its thumbnail, via DecAPI.
  - **GitHub:** commits this month, busiest repo, lines written in one of this week's top languages, latest public activity.
  - **Discord (DM):** online status, custom status, current game, via [Lanyard](https://github.com/Phineas/lanyard).
  - **Discord (Server):** server name, online and member counts, via Discord's invite API.
  - **Spotify:** the song I'm playing with album art, via [Now Playing for Spotify](https://spotify.aiden.tv/); otherwise the playlist with a random song from it.
  - **Steam:** current game, via Lanyard.
  - **Bluesky:** followers, posts and my latest post.
- A "psst… hover the buttons 👀" hint toast once, 30 seconds in.
- "🎵 Song · Artist" above the clock while I was listening to something.

Known problems if it comes back:

- Lanyard is blocked in my region (connection reset), so Discord and Steam only ever showed fallbacks here. The plan was for AluBot or IreBot to publish my presence as JSON (a CORS endpoint, or a `status.json` pushed to the repo) instead. Spotify can't come from that feed, since Spotify Rich Presence doesn't work in my region either. Last.fm is blocked too.
- Twitch has no public "last live" time. IreBot sees online/offline events, so it could publish the last offline time (plus last title/game) in that same feed, for "last streamed X ago".
- The playlist came from Spotify's public embed page, which stops at 100 songs ("100+ songs · 6+ hours"). A Spotify developer app (client-credentials, `GET /playlists/{id}/tracks`, paginated) would give exact numbers and "latest addition". developer.spotify.com was unreachable from my region, so this needs a working VPN first.

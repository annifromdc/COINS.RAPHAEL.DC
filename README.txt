COINS profile site (optimized)

DEPLOY: upload everything in this folder to the ROOT of the GitHub Pages repo (replace the old files).
Settings > Pages > Deploy from a branch > main > /(root).

WHAT CHANGED
- video.mp4 recompressed (22.5 MB -> about 2 MB). It only plays dimmed behind the page, so it looks the same.
- Video skips on Data Saver / 2G, pauses when the tab is hidden, and resumes on first tap if autoplay is blocked.
- Phone motion is smoothed and only animates while scrolling (less battery/CPU); lighter blur on phones.
- "click for aura" now works (it never received clicks before).
- Live Discord presence updates the phone itself: status icon, Spotify or game card with a ticking timer, tab title.
  Instant load via REST, then live socket. Needs Coins to be in discord.gg/lanyard. Falls back to the reference profile.
- Skip link, side dots, keyboard (Up/Down, PageUp/PageDown, 1-4, M for sound), Share button, section fade-in,
  reduced-motion support, link-preview tags, favicon.
- Unused files left out (avatar.svg, discord-profile.webp).

TIP: for link previews on Discord/Twitter set og:image in index.html to the full URL,
e.g. https://YOURNAME.github.io/REPO/poster.webp

EDIT: Discord ID / handle / default status are in CONFIG at the top of the script.

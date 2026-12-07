# Coins — profile website

## Upload to GitHub Pages
1. Create a separate GitHub repository for your friend.
2. Upload every file in this folder to the repository root:
   - `index.html`
   - `video.mp4`
   - `poster.webp`
   - `avatar.svg`
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish the site.

## Customize
Edit the `CONFIG` object in `index.html`:
- `name`, `handle`, `discordId`, `role`, `intro`
- `video`, `poster`
- `statusFallback`, `activityTitle`, `activityDetail`
- `about` cards and `theme` colours

Replace `avatar.svg` with the friend's actual avatar if available, and update the avatar image `src` in `index.html` if you use a different filename.

## Video and live presence
The included `video.mp4` is H.264 video with AAC audio, 1280×720, about 37 seconds long and 22.5 MB. It is configured as a muted, looping, inline background video. Browsers may restrict autoplay in some circumstances; the sound button lets visitors enable audio.

Live Discord presence and Spotify activity use the public Lanyard WebSocket service. The Discord user must be opted into Lanyard for live presence to appear. The profile still displays the configured fallback status if live presence is unavailable.

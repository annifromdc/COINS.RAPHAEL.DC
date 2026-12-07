# Coins — profile website

## Upload to GitHub Pages
1. Create a new GitHub repository for your friend (keep it separate from your own website).
2. Upload every file in this folder to the repository root:
   - `index.html`
   - `video.mp4`
   - `poster.webp`
   - `avatar.svg`
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main**, folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish the site.

## Customize
Open `index.html` and edit the `CONFIG` object near the bottom:
- `name`, `handle`, `discordId`, `role`, `intro`
- `about` cards
- `statusFallback`, `activityTitle`, `activityDetail`

Replace `avatar.svg` with your friend's actual avatar if you have it. If you use a WebP image, update the avatar `src` in the HTML to `avatar.webp`.

The uploaded video is included as `video.mp4` and used as the full-page background. It is about 37 seconds long and approximately 65 MB, so the first load may take a little while on mobile data.

Live Discord presence and Spotify activity use the public Lanyard WebSocket service. The Discord user must be opted into Lanyard (for example, by joining the Lanyard Discord server) for live presence to appear. The page still works with the fallback status if live presence is unavailable.

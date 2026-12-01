# Christmas availability page

Static site: no build step, no server.

## Put it on GitHub Pages
1. Drop this whole `xmas` folder into your repo (for example the `ops` repo, so it appears at `https://makiramen.github.io/ops/xmas/`). Keep `.nojekyll` and the `images` folder with it.
2. Commit and push. Pages publishes it within a minute or two.
3. Share the link with staff.

## Change things
- Everything you'd want to edit sits at the top of the `<script>` in `index.html`: staff names, photos and captions, the jokes (`TICKER`, `QUIPS`, `REPLIES`, `GREET`), the dates, and which days are closed (`CLOSED`).
- Your own photos: copy them into `images/`, then edit the `PHOTOS` list (`src` and `cap`). Landscape photos work best.
- This page is public once it's on GitHub Pages. It holds first names only and stores nothing. Replies go back to you by WhatsApp message.

## Weekly page
`weekly.html` is the everyday version. Staff pick a week (this week plus the next seven), answer seven days, and send it. Its jokes and staff list are at the top of its own script. It will be at `.../weekly.html`.

# Angel & Akhil — Betrothal Invitation

Single-page invitation in plain HTML, CSS and vanilla JavaScript. No dependencies.

**Monday, 18th January 2027**
Betrothal: 4:30 PM, St. Francis Xavier's Pilgrim Church, Sampaloor
Reception: 6:00 PM, Agape Parish Hall, Kadukutty, Chalakudy

## Run locally

    python3 -m http.server 8000

Then open http://localhost:8000

## Deploy to GitHub and Vercel

1. Create a GitHub repository and upload the contents of this folder (`index.html` at the top level).
2. In Vercel: **Add New → Project**, import the repository and press **Deploy**. Leave the settings as they are.

`vercel.json` writes your production domain into the share preview links (`og:url`, `og:image`)
during the build. This needs "Automatically expose System Environment Variables" to be on in the
Vercel project settings (it is by default). After adding a custom domain, redeploy once.

Hosting somewhere else? Replace `https://YOUR-DOMAIN` (two places in `index.html`) with your address.

After deploying, send the link to yourself on WhatsApp to check the preview.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site |
| `aa.png`, `aa-black.png` | AA monogram (gold, black) |
| `hero-bg.webp`, `dove.png` | Hero artwork |
| `dove(1).png` | Spare dove artwork (not shown on the page) |
| `music.mp3` | Background music |
| `map-church.png`, `map-reception.png` | Location placeholders |
| `og-image.png` | 1200 × 630 share preview |
| `vercel.json` | Deployment settings |

## Common changes

- **Real maps:** replace `map-church.png` / `map-reception.png`, keeping the file names (3:2, e.g. 1536 × 1024).
- **Countdown:** edit the `target` date in the script at the bottom of `index.html`.
- **Text:** all wording is in `index.html`.

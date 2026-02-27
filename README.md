# Luka Morris — Architect Website

## How to swap a photo

Each image has a fixed filename. To update it:
1. Rename your new photo to match the filename below
2. In GitHub, go to the `img/` folder
3. Click **Add file → Upload files**
4. Drop your new file in — GitHub will ask if you want to replace the existing one
5. Click **Commit changes** — the site updates within 30 seconds

---

## Image filenames

| File | Where it appears |
|------|-----------------|
| `img/hero.jpg` | Right-hand panel on the homepage |
| `img/about.jpg` | Photo in the About section |
| `img/port-1.jpg` | Portfolio — Project 01 (22 Hill Street) |
| `img/port-2.jpg` | Portfolio — Project 02 (WC interior) |
| `img/port-3.jpg` | Portfolio — Project 03 (Residential) |
| `img/neg-ext.jpg` | Casa Negreira — top wide photo |
| `img/neg-int1.jpg` | Casa Negreira — bottom left photo |
| `img/neg-int2.jpg` | Casa Negreira — bottom right photo |

---

## Tips for photos

- **Format:** JPG is fine. PNG works too.
- **Size:** Aim for under 500KB per image. Use [Squoosh](https://squoosh.app) (free, browser-based) to compress if needed.
- **Orientation:** Landscape photos work best for `hero`, `port-*`, and `neg-ext`. Portrait works for `about` and `port-2`.
- **Filename must match exactly** — including lowercase. `Hero.jpg` won't work; `hero.jpg` will.

---

## To edit text (project descriptions, bio, contact details)

Open `index.html` in any text editor (Notepad, TextEdit, VS Code).  
Search for the text you want to change and edit it directly.  
Save and upload the file to GitHub the same way as images.

Look for `<!-- SWAP: -->` comments throughout the HTML — these mark every image location.

---

## One-time setup: connecting GitHub to Netlify

1. Create a free account at [github.com](https://github.com) if you don't have one
2. Create a new **private repository** called `luka-morris-website`
3. Upload all files (index.html + the entire img/ folder) via **Add file → Upload files**
4. Go to [netlify.com](https://netlify.com) → **Add new site → Import an existing project**
5. Connect to GitHub and select your repository
6. Leave all settings as default → **Deploy site**
7. Netlify gives you a URL like `random-name.netlify.app`
8. You can set a custom domain later from the Netlify dashboard

After this, every time you update a file on GitHub, Netlify rebuilds automatically.

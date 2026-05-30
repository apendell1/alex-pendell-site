# Alex Pendell — Personal Brand Site

A clean, editorial single-page site. Static HTML/CSS/JS — **no build step**.

## Files

```
index.html      All sections (hero, story, building, writing, connect, footer)
styles.css      Warm editorial design system
main.js         Scroll-aware header + subtle reveal motion
favicon.svg     Brand mark
og-image.png    Social share image
netlify.toml    publish = "." (deploy from root, no build)
README.md       This file
```

## Deploy on Netlify

### Option A — Import from GitHub (recommended)

1. Create a new GitHub repo and push these files (all at the repo **root**):
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. In Netlify: **Add new site → Import an existing project → GitHub**, pick the repo.
3. Leave **Build command** empty and set **Publish directory** to `.` (already configured in `netlify.toml`). Click **Deploy**.

### Option B — Drag & drop

Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drop this folder. Done.

## Where the form submissions appear

The contact form is a **Netlify Form** — no backend needed. It works automatically once deployed on Netlify (it does **not** capture submissions when opened locally as a file).

- Form name: **contact**
- Submissions land in your Netlify dashboard under **Site → Forms → contact**.
- Includes a hidden honeypot field (`bot-field`) to reduce spam.
- To get emailed on each signup: **Site configuration → Forms → Form notifications → Add notification → Email**.

> Note: Netlify detects forms at deploy time by reading the static HTML. The required pieces are already in place: `data-netlify="true"`, a hidden `form-name` input, and the honeypot. No extra setup required.

## The Skool button

The hero/"What I'm building" section links to your Skool community and opens in a new tab:
`https://www.skool.com/financial-stability-academy-5701/about`

## Customizing

- **Social links:** update the Threads and LinkedIn `href`s in the **Connect** section of `index.html`.
- **Email:** the `mailto:` link uses `alex.pendell1@gmail.com` — change if needed.
- **Colors/fonts:** edit the CSS variables at the top of `styles.css`.
- **Writing cards:** replace the three placeholder cards in the **Writing & ideas** section with real posts (add `href` links).

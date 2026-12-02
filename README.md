# Seaside Heights Historical Society website

A static rebuild of [seasideheightshistory.org](https://www.seasideheightshistory.org/), made for free hosting on GitHub Pages. It's plain HTML, CSS, and a little JavaScript, with no build step and nothing to install.

## Structure

```
index.html                  Home
museum/index.html           Visit the Museum (hours, map, collection gallery)
carousel-history/index.html Carousel History
projects/index.html         Projects + Other Projects (with galleries)
events/index.html           Events
get-involved/index.html     Get Involved
membership/index.html       Membership (2026 application PDF)
contact/index.html          Contact + Board of Trustees
events-1/, membership-app/, other-projects/   Redirects from the old Wix URLs
assets/css/styles.css       All styling (colors are defined at the top)
assets/js/main.js           Mobile menu, gallery lightbox, scroll effects
assets/img/                 Images (galleries have full-size + thumbs/)
assets/docs/                Membership application PDF
```

The header and footer are repeated on every page. If you change a nav link, phone number or email, find-and-replace it across all `index.html` files.

## Preview locally

From this folder, run:

```
python -m http.server 8000
```

Then open http://localhost:8000. Opening the files directly by double-clicking works for single pages, but links between pages need the server.

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `seaside-heights-history`.
2. Push this folder to it:
   ```
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<you>/seaside-heights-history.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` / `(root)` and save.
4. After a minute the site is live at `https://<you>.github.io/seaside-heights-history/`.

### Use the real domain (seasideheightshistory.org)

1. In **Settings → Pages → Custom domain**, enter `www.seasideheightshistory.org` and save. This adds a `CNAME` file to the repo.
2. At your domain registrar, point the domain to GitHub:
   - `CNAME` record: `www` → `<you>.github.io`
   - `A` records for the bare domain `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Once DNS works, tick **Enforce HTTPS**.
4. Cancel the Wix premium plan only after the new site is live.

The page URLs match the old Wix URLs, so existing links and search results keep working.

## Common updates

- **Hours:** search for `PM &ndash;`. Hours appear on the home, museum, and events pages.
- **Membership year or PDF:** replace `assets/docs/2026-membership-application.pdf` and update the "2026" text in `membership/` and `get-involved/`.
- **Board of Trustees:** `contact/index.html`
- **Events:** `events/index.html`

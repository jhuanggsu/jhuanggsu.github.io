# Personal academic website

Plain HTML + CSS. No framework, no build step. Hosted free on GitHub Pages.

```
index.html         Home: bio and news
research.html      research areas, students, prospective students
publications.html  publication list
teaching.html      courses and certificates
service.html       service, editorial work, honors
style.css         colors, fonts, layout (tokens at the top)
assets/photo.svg  placeholder headshot (replace with photo.jpg)
assets/favicon.svg
cv.pdf            add your CV here
.nojekyll         tells GitHub to serve files as-is
```

## Publish on GitHub Pages (one time, ~5 minutes)

1. Create a GitHub account if needed. Create a new **public** repository named exactly
   `<your-username>.github.io`.
2. Upload these files (drag and drop on the repo page, or use git):
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
4. After a minute, the site is live at `https://<your-username>.github.io`.

## Updating

Edit the page you want to change, then `git add . && git commit -m "Update news" && git push`.
The site refreshes in about a minute. Every place to edit is marked with `EDIT` or `[brackets]`.

- **Sidebar and tabs** are repeated in every page. If you change your email or add a link,
  change it in all five files (a find-and-replace across files in VS Code does this in one step).
- **Add a page:** copy `teaching.html`, rename it, replace the content, and add a tab link to
  the `<nav class="tabs">` block in every page.
- **News** (index.html): copy an `<li>` in the News list, newest first.
- **Publication** (publications.html): copy an `<li>` inside `<ol class="pubs">`; add a new `<h3 class="year">` for a new year.
- **Photo:** save a square image as `assets/photo.jpg` and change `src="assets/photo.svg"`.
- **Colors/fonts:** change the variables at the top of `style.css`.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit
http://localhost:8000.

## Optional: custom domain

Buy a domain (e.g. `yourname.com`), add a file named `CNAME` containing just the domain,
then set the DNS records listed under Settings → Pages → Custom domain.
GSU may also let you link it from your faculty profile page.

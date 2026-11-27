# Sabbir Hossen: Portfolio

Personal portfolio built with plain HTML, CSS and JavaScript. No build step, no dependencies.

Live site: https://mksabbir.tech

## Features
- Responsive layout, accessible nav with keyboard support and a skip link
- Light/dark theme (follows the system, with a manual toggle)
- Typing effect written in plain JS (respects "reduce motion")
- Optimized WebP images, SEO and social-share meta tags, sitemap and robots.txt
- Auto-deploy to GitHub Pages with GitHub Actions

## Structure
```
index.html        page content
404.html          not-found page
css/style.css     all styles (theme colors are the variables at the top)
js/main.js        menu, theme toggle, typing effect
assets/           images and CV
CNAME             custom domain
.github/workflows/deploy.yml
```

## Run locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000

## Deploy
1. Push to the `main` branch.
2. In the repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. The workflow in `.github/workflows/deploy.yml` publishes the site on every push.

## Customize
- Edit text, projects and links in `index.html`. Project links currently marked `#` need your real URLs.
- Replace `assets/resume-example.pdf` with your real CV (keep the file name, or update the link).
- If you change the domain, update `CNAME`, the `canonical`/`og:` URLs in `index.html`, and `sitemap.xml`.

## License
MIT

# Zeenaf website

Source for **[web.zeenaf.com](https://web.zeenaf.com)**, the website of Zeenaf: fast, mobile-friendly websites, PDF brochures, Google Business Profile setup and local SEO for small businesses.

🔗 Live site: https://web.zeenaf.com/ (English) · https://web.zeenaf.com/ta/ (Tamil)

## What's in here

| Path | What it is |
|---|---|
| `index.html` | English home page |
| `privacy.html` | Privacy policy (English, linked from both footers) |
| `ta/index.html` | Tamil home page |
| `CNAME` | Custom domain for GitHub Pages (`web.zeenaf.com`) |
| `sitemap.xml`, `robots.txt` | Search engine files (with `hreflang` links between English and Tamil) |
| `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Site icons (zn logo) |
| `og-image.png` | Preview image for social sharing |
| `work-alhayy.jpg`, `work-alhayy-m.jpg` | Portfolio screenshots (desktop and mobile) |

It's a plain static site: no build step, no framework. Edit the HTML and push.

## Hosting

- Hosted on **GitHub Pages** from the `main` branch (root folder).
- Domain registered at GoDaddy. DNS: `CNAME web` → `jasuhail.github.io`. (zeenaf.com itself is the Zeenaf AI coming-soon page, repo `jasuhail/zeenaf-home`.)
- `zeenaf.com` is verified on the **jasuhail** GitHub account, so only repositories owned by that account can publish to `zeenaf.com` and its subdomains. Keep this repo under jasuhail.
- HTTPS is enforced.

## Making changes

1. Create a branch and edit the files.
2. Keep the English and Tamil pages in step, and update `lastmod` in `sitemap.xml` when content changes.
3. Open a pull request and merge it into `main`. GitHub Pages redeploys automatically in a minute or two.

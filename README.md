# KANIIO AGENCY website

Single-page website for KANIIO AGENCY: digital marketing, web design, web development and branding.

## Files
- `index.html`: the complete site (HTML, CSS, JS, images and showreel videos are embedded, so it works as one file).
- `assets/`: the original optimised source images, videos, logo and favicon, kept for editing and re-use.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Configure
Near the bottom of `index.html`, edit this line:

    var CONFIG={whatsapp:"27601751409",email:"kaniioagency@gmail.com"};

WhatsApp number: digits only, with country code. All WhatsApp buttons and the contact form use it.

## Deploy
- GitHub Pages: Settings > Pages > Deploy from branch > `main` / root.
- Netlify, Vercel or Cloudflare Pages: connect this repository, no build command, publish directory `/`.

## Domain
The site is set up for **kaniioagency.online** (canonical URL, share tags, `CNAME`, `robots.txt`, `sitemap.xml`).
At your domain registrar, point the domain to your host. For GitHub Pages: add four `A` records for the apex domain (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a `CNAME` record for `www` pointing to `<your-github-username>.github.io`. Then enable "Enforce HTTPS" in Settings > Pages.

## Notes
- Confirm you have the rights to use all photos and videos on a commercial site.

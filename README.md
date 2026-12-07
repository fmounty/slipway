# Slipway Studio website

The website for [slipwaystudio.co.uk](https://slipwaystudio.co.uk): a one-page site for Slipway, an independent product studio building apps, websites and custom software.

It's plain HTML, CSS and a few lines of JavaScript. There's no build step and nothing to install.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The homepage: hero, services, work, process, about, contact |
| `styles.css` | All styles. Brand colours and fonts are CSS variables at the top |
| `main.js` | Mobile menu and footer year |
| `404.html` | Page-not-found page |
| `assets/` | Logo files, favicon and the social share image |
| `CNAME` | Tells GitHub Pages to serve the site on slipwaystudio.co.uk |

## Preview locally

Open `index.html` in a browser, or run a tiny local server from this folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publish with GitHub Pages (free)

1. In this repo on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. Under **Custom domain**, it should already show `slipwaystudio.co.uk` (from the `CNAME` file).
4. At your domain registrar, add these DNS records for `slipwaystudio.co.uk`:
   - Four `A` records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - A `CNAME` record for `www` pointing to `fmounty.github.io`
5. Once the DNS check passes (can take up to a day), tick **Enforce HTTPS**.

## Editing

- **Text:** edit `index.html` directly. Each section is marked with a comment (`<!-- Services -->`, `<!-- Work -->`, …).
- **Colours and fonts:** change the variables at the top of `styles.css`.
- **Contact email:** search for `hello@slipwaystudio.co.uk` in `index.html`.
- **LinkedIn link:** in the footer of `index.html`, replace `https://www.linkedin.com/` with your company page URL.

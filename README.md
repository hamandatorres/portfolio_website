# Portfolio website

Carlos Chavez's personal portfolio. Plain HTML, CSS and JavaScript, with no build step.

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `about.html` | About page |
| `index.css` | Shared theme, plus home page styles |
| `about.css` | About page layout |
| `portfolio.js` | Home page animations and link effects |
| `Carlos-Chavez-Resume.pdf` | Resume download, without a phone number because this repo is public |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Preview locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Keep links between pages relative (`about.html`, not `/about.html`), so they work both on the custom domain and at `hamandatorres.github.io/portfolio_website/`.

## Deployment

The site is hosted on GitHub Pages, published from the root of the `main` branch. Merging to `main` publishes it, usually within a few minutes.

1. Create a branch from `main`.
2. Make and preview your changes, then open a pull request into `main`.
3. Merge, then check the live site.

To undo a bad deploy, revert its pull request on GitHub and merge the revert.

## Custom domain

`carlosachavez.com` is registered with Epik. DNS records for GitHub Pages:

| Type | Host | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `hamandatorres.github.io` |

Saving the domain under **Settings → Pages** adds a `CNAME` file to `main`. Don't delete it. See [GitHub's custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

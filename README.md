# mlb-edge-app-domain

This repository powers **https://app.themlbedge.com** via GitHub Pages. Its sole
purpose is to serve a branded landing page that immediately redirects visitors to
the live MLB Edge Streamlit application at
**https://mrbets850.streamlit.app/**.

## Why this repo exists

Streamlit Community Cloud does not issue a TLS certificate for the custom
hostname `app.themlbedge.com`, so pointing the subdomain directly at
`mrbets850.streamlit.app` produces an SSL certificate mismatch and the site
fails to load over HTTPS.

GitHub Pages, by contrast, provisions a free Let's Encrypt certificate for any
custom domain configured through it. So we use GitHub Pages as a thin HTTPS
front door that immediately forwards visitors to the Streamlit app.

## How it works

- `index.html` — branded MLB Edge / MrBets850 splash page. It performs an
  instant client-side redirect (`window.location.replace`) plus a `<meta>`
  refresh fallback to `https://mrbets850.streamlit.app/`. A visible
  **Launch MLB Edge** button is shown in case JavaScript is disabled.
- `CNAME` — contains exactly `app.themlbedge.com`. GitHub Pages uses this to
  bind the custom domain and request a TLS certificate.
- GitHub Pages is configured to deploy from the `main` branch, root (`/`).

## Required DNS change

For this to work, the `app` subdomain of `themlbedge.com` must point at GitHub
Pages, **not** at Streamlit. At your DNS provider, replace the existing record
with:

```
Type:   CNAME
Name:   app
Value:  mrbets850.github.io
```

Some DNS providers normalize the value to lowercase automatically; if yours
requires lowercase, use `mrbets850.github.io` exactly as written above (GitHub's
Pages host is case-insensitive in practice, but lowercase is the safe choice).

Do **not** use `Mrbets850.github.io` with the uppercase `M` if your provider
rejects mixed case — the lowercase form resolves identically.

After DNS propagates (typically a few minutes), GitHub Pages will issue the
HTTPS certificate for `app.themlbedge.com` and the redirect will be live.

## What this repo does NOT touch

- The main marketing site repo for `themlbedge.com`.
- The Streamlit application repo at `mrbets850.streamlit.app`.

Both of those remain unchanged.

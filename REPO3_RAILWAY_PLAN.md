# Repo 3 — Railway Migration Plan
**Repository:** `mlb-edge-app-domain`  
**URL:** https://github.com/Mrbets850/mlb-edge-app-domain  
**Assessed:** 2026-05-20

---

## A. What This Repo Does

This repository is a **3-file static website** hosted on GitHub Pages. It has no application code, no backend logic, no database, no Python, and no dependencies.

Its only job is to solve one specific problem:

> Streamlit Community Cloud cannot issue an HTTPS certificate for a custom domain like `app.themlbedge.com`. Pointing DNS directly at Streamlit causes an SSL error. GitHub Pages *can* issue a free TLS certificate for a custom domain, so this repo acts as an HTTPS front door that instantly redirects every visitor to the real Streamlit app.

**The three files:**

| File | Purpose |
|------|---------|
| `index.html` | Branded splash page that immediately redirects visitors to `https://mrbets850.streamlit.app/` using both a `<meta refresh>` tag and a JavaScript `window.location.replace()` call |
| `CNAME` | Contains `app.themlbedge.com` — tells GitHub Pages which custom domain to serve and get a TLS certificate for |
| `README.md` | Explains the SSL workaround and the required DNS setup |

**The current flow:**

```
Visitor types app.themlbedge.com
        ↓
DNS CNAME → mrbets850.github.io (GitHub Pages)
        ↓
GitHub Pages serves index.html with TLS certificate
        ↓
index.html instantly redirects to mrbets850.streamlit.app
        ↓
Visitor sees the Streamlit app
```

**Repository size:** 1 commit, 3 files, zero runtime dependencies.  
**Category:** Utility / Support repo — it is a DNS and TLS workaround, not an application.

---

## B. Does It Belong in Railway?

**No. Do not deploy this repo to Railway.**

Here is the plain-English reason: this repo exists *only* because Streamlit could not handle a custom HTTPS domain on its own. **Railway does not have that limitation.** Railway supports custom domains with automatic TLS certificates natively, out of the box.

Once your main app is running on Railway:

- Railway will serve your app at a URL like `yourapp.up.railway.app`.
- You can add `app.themlbedge.com` as a custom domain directly inside Railway's dashboard.
- Railway will issue the HTTPS certificate automatically.
- The redirect workaround this repo provides becomes **completely unnecessary**.

Deploying this repo to Railway would cost you a service slot and a small amount of money for zero benefit. GitHub Pages handles it for free and will continue working throughout your migration.

---

## C. What Kind of Service Would It Be (If Deployed)?

This question does not apply — it should not be deployed. For completeness only:

If you *were* to deploy it, it would be a **static site** (Railway calls this a "Static" service). No server process, no build step, just HTML files served from a CDN.

---

## D. Minimum Changes Required

### During the Migration

**While your main app is still on Streamlit:** No changes needed. Leave this repo exactly as-is. GitHub Pages continues to redirect `app.themlbedge.com` → Streamlit.

**When your main app goes live on Railway:** You need to do two things:

1. **Update `index.html`** — change the redirect target from `https://mrbets850.streamlit.app/` to your new Railway URL (e.g. `https://yourapp.up.railway.app/` or your custom domain directly).

   The lines to change are:
   - Line 9: `<meta http-equiv="refresh" content="0; url=https://mrbets850.streamlit.app/">`
   - Line 10: `<link rel="canonical" href="https://mrbets850.streamlit.app/">`
   - Lines 79, 80, 84: The `href` attributes pointing to Streamlit

2. **Add your custom domain in Railway** — Go to your Railway service → Settings → Domains → Add Custom Domain → enter `app.themlbedge.com`. Railway will give you a value to put in DNS.

3. **Update DNS** — Change your `app` DNS record from pointing at `mrbets850.github.io` to pointing at Railway's domain. Railway will show you the exact value.

After DNS propagates, visitors to `app.themlbedge.com` go directly to Railway with no redirect hop. At that point this repo is retired.

### What You Can Skip

- No Dockerfile needed.
- No `railway.toml` needed.
- No `requirements.txt` needed.
- No Procfile needed.
- No environment variables needed.

---

## E. Final Recommendation

**Keep in GitHub only. Do not deploy to Railway. This repo becomes obsolete once the main app is on Railway.**

### Step-by-step path forward

| Step | When | Action |
|------|------|--------|
| 1 | Now | Do nothing. Leave this repo on GitHub Pages as-is. |
| 2 | When main app is deployed on Railway | Update the three Streamlit URLs in `index.html` to point to your Railway URL. Commit and push. GitHub Pages auto-deploys from `main`. |
| 3 | After main app is stable on Railway | Add `app.themlbedge.com` as a custom domain inside Railway's dashboard. |
| 4 | After Railway gives you the new DNS value | Update your DNS `app` CNAME from `mrbets850.github.io` to Railway's provided value. |
| 5 | After DNS propagates | The custom domain points directly at Railway. No redirect hop. GitHub Pages is no longer needed. |
| 6 | Optional cleanup (much later) | Archive or delete this repo once you are confident the old GitHub Pages redirect is no longer needed. There is no rush — GitHub repos are free and this one takes negligible space. |

### Why this is the right call

- **Zero Railway cost.** One fewer service to pay for.
- **Zero setup work right now.** You have more important things to migrate.
- **Nothing is lost.** The repo stays in GitHub exactly as it is.
- **The redirect still works** during the entire migration period.
- **Railway solves the original problem better** than this workaround ever could — direct custom domain with TLS, no extra hop.

### What this repo is NOT

- It is not your main app.
- It is not a worker or scheduled job.
- It is not a data pipeline.
- It is not something that runs code.

It is a sticky note that says "go here instead" — and once Railway is live with your custom domain, you won't need the sticky note anymore.

---

*This document is read-only analysis. No code was modified.*

# consulyticsai-website

Source for [www.consulyticsai.com](https://www.consulyticsai.com). The domain and email are at
GoDaddy; the website is hosted free on GitHub Pages.

## How it works

- Everything inside `site/` is the website, exactly as it is served (HTML, CSS, JS, images).
- Each push to `main` that changes `site/` runs **Deploy to GitHub Pages**
  (`.github/workflows/pages.yml`). The live site updates about a minute later.
- `site/.htaccess` is kept for Apache hosting but is not published to GitHub Pages.
  GitHub Pages serves HTTPS and `404.html` on its own.

## One-time setup

### 1. GitHub

1. *Settings → General → Danger Zone → Change visibility → Public.*
   (GitHub Pages on a free plan needs a public repo.)
2. *Settings → Pages → Build and deployment → Source:* **GitHub Actions**.
3. *Settings → Pages → Custom domain:* `www.consulyticsai.com` → **Save**.

### 2. GoDaddy DNS

In GoDaddy, open *Domains → consulyticsai.com → DNS*. If GoDaddy says the domain is connected to
the Websites + Marketing site, disconnect it there first.

Change **only** these records. Leave MX, TXT, SRV and the email-related CNAME records
(`autodiscover`, `email` and so on) alone, or email stops working.

| Type  | Name  | Value                 | Action                                           |
|-------|-------|-----------------------|--------------------------------------------------|
| A     | `@`   | `185.199.108.153`     | Edit the existing `@` A record to this value     |
| A     | `@`   | `185.199.109.153`     | Add                                              |
| A     | `@`   | `185.199.110.153`     | Add                                              |
| A     | `@`   | `185.199.111.153`     | Add                                              |
| CNAME | `www` | `mtbashir.github.io`  | Edit the existing `www` record (or add it)       |

Remove any other A, AAAA or forwarding entry for `@`.

### 3. HTTPS

DNS changes take from a few minutes to a few hours. When *Settings → Pages* shows the DNS check
as successful, tick **Enforce HTTPS**. `consulyticsai.com` then redirects to `www.consulyticsai.com`
automatically.

### 4. Optional: protect the domain

Under your GitHub profile, open *Settings → Pages → Add a domain*, enter `consulyticsai.com`, and add
the TXT record it shows in GoDaddy DNS. This stops anyone else's GitHub Pages site claiming
your domain.

## Updating the site

Change files under `site/` and push to `main`. Progress shows under the *Actions* tab.

## Rolling back

Revert the commit and push, or open *Actions → Deploy to GitHub Pages*, pick an older run and
choose *Re-run all jobs*.

## Hidden content

- `hidden/` holds pages taken off the site for now; nothing in it is published.
  `hidden/cai-vision/` is the CAI.Vision page. To bring it back, move it to `site/cai-vision/`
  and undo the commit "Hide the CAI.Vision page for now" for the links.
- Parts of pages hidden for now are wrapped in HTML comments (`<!-- ... -->`), for example the
  team section on the home page.

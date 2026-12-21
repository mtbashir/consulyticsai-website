# consulyticsai-website

Source for [www.consulyticsai.com](https://www.consulyticsai.com), hosted on GoDaddy.

## How it works

- Everything inside `site/` is the website, exactly as it is served (HTML, CSS, JS, images).
- Each push to `main` that changes `site/` runs **Deploy to GoDaddy**
  (`.github/workflows/deploy.yml`). It uploads the changed files to the hosting
  folder over FTPS.
- The deploy only adds or overwrites files. Files on the server that this repo
  never uploaded (the old site, `.htaccess`, email or other folders) are left in place.
- The deploy skips itself, with a warning, until the FTP secrets below are saved
  and `site/index.html` exists.

## One-time setup (GoDaddy cPanel hosting)

1. **Get FTP details.** In GoDaddy, open *My Products → Web Hosting → Manage → cPanel Admin*.
   Under *Files → FTP Accounts*, use the main account or create one whose directory is
   `public_html`. Note the **FTP server** (shown under *Configure FTP Client*, for example
   `ftp.consulyticsai.com`), the **username** and the **password**.
2. **Save them in GitHub.** In this repo, open *Settings → Secrets and variables → Actions →
   New repository secret*, and add:

   | Secret          | Example                      |
   |-----------------|------------------------------|
   | `FTP_SERVER`    | `ftp.consulyticsai.com`      |
   | `FTP_USERNAME`  | `deploy@consulyticsai.com`   |
   | `FTP_PASSWORD`  | *(the FTP password)*         |

3. **Optional variables** (*Variables* tab, same page). Set these only if the defaults don't fit:

   | Variable           | Default        | When to change                                                  |
   |--------------------|----------------|-----------------------------------------------------------------|
   | `FTP_SERVER_DIR`   | `public_html/` | The FTP account opens straight into the web folder: use `./`    |
   | `FTP_PROTOCOL`     | `ftps`         | Use `ftp` only if FTPS fails                                    |
   | `FTP_PORT`         | `21`           | Rarely                                                          |
   | `FTP_TLS_SECURITY` | `loose`        | Use `strict` if `FTP_SERVER` is the server's own hostname       |

4. **Back up the current site.** Open *Actions → Back up live site → Run workflow*.
   When it finishes, download the `site-backup-N` artifact from the run page and keep it.

## Updating the site

Change files under `site/` and push to `main`. The deploy shows under the *Actions* tab and
takes about a minute. To run it again without a change, use *Actions → Deploy to GoDaddy →
Run workflow*.

## Rolling back

Revert the commit and push, or upload the files from a backup artifact through
cPanel's *File Manager*.

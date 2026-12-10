# Hakeemo91.github.io

Public site for Mahmoud Abdelhakeem's apps: app pages, privacy policies and support pages, plus the list of store links. App source code is in private repos.

## Structure (one folder per app)

| Folder | Served at | What |
|---|---|---|
| `jewel-cascade/` | /jewel-cascade/ | Jewel Cascade app page (and its README) |
| `jewel-cascade/privacy/` | /jewel-cascade/privacy/ | Jewel Cascade privacy policy |
| `oil-gas-calculator/` | /oil-gas-calculator/ | Oil & Gas Calculator app page (with screenshots) |
| `oil-gas-calculator/privacy/` | /oil-gas-calculator/privacy/ | Oil & Gas Calculator privacy policy |
| `oil-gas-calculator/support/` | /oil-gas-calculator/support/ | Oil & Gas Calculator support |
| `courier-field/` | /courier-field/ | Courier Field landing page |
| `courier-field/privacy/` | /courier-field/privacy/ | Courier Field privacy policy |
| `app-ads.txt` | /app-ads.txt | AdMob app-ads.txt (must stay at the root) |
| `LINKS.md` | n/a | All store, privacy, support and website links per app (excluded from the Jekyll build) |
| `_config.yml` | n/a | Enables the `jekyll-redirect-from` plugin |

## Old URLs

The old capitalised folders were removed. Their URLs still work because each new page's `index.html` starts with YAML front matter containing `redirect_from:` entries for its old path(s). GitHub Pages builds the site with Jekyll and the `jekyll-redirect-from` plugin, which generates a small redirect page (meta refresh) at each old URL.

Once the store listings use the new URLs, the `redirect_from` lines can be removed (see LINKS.md).

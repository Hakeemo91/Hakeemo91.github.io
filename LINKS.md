# Links for all apps

Single source of truth for store, privacy, support and website URLs. App code lives in private repos (`JewelCascade`, `OilGasCalculator`, `CourierField`, `RogueAvenue`).

Since 2026-12-10 this repo uses **one folder per app**. `app-ads.txt` must stay at the repo root.

> **Action needed:** update the store listings to the new URLs: App Store Connect (privacy policy URL and support URL) and Play Console (privacy policy). The old URLs are kept alive by `redirect_from:` entries in the YAML front matter at the top of each new page's `index.html` (built by the `jekyll-redirect-from` plugin). Once every store listing uses the new URLs, those `redirect_from` lines can be removed.

Account-wide: app-ads.txt https://hakeemo91.github.io/app-ads.txt (AdMob)

---

## Jewel Cascade (iOS + Android)

| Item | URL |
|---|---|
| App page | https://hakeemo91.github.io/jewel-cascade/ |
| Privacy policy | https://hakeemo91.github.io/jewel-cascade/privacy/ |
| Apple App Store | https://apps.apple.com/us/app/jewel-cascade/id6802030286 (live) |
| Google Play, `com.mahmoud.magicjewelry` | https://play.google.com/store/apps/details?id=com.mahmoud.magicjewelry (closed testing; production pending) |

Contact: mahmoud.ahakeem@gmail.com

## Oil & Gas Calculator (iOS, Android + Huawei, Windows)

| Item | URL |
|---|---|
| App page | https://hakeemo91.github.io/oil-gas-calculator/ |
| Privacy policy | https://hakeemo91.github.io/oil-gas-calculator/privacy/ |
| Support | https://hakeemo91.github.io/oil-gas-calculator/support/ |
| Google Play, `com.mahmoud.swtcalculator` | https://play.google.com/store/apps/details?id=com.mahmoud.swtcalculator |
| Apple App Store, `com.mahmoud.SWT-Calculator` | not yet recorded |
| Microsoft Store / Huawei AppGallery | not yet recorded |

Contact: mahmoud.ahakeem@icloud.com

## Courier Field (Android, Unity)

| Item | URL |
|---|---|
| App page | https://hakeemo91.github.io/courier-field/ |
| Privacy policy | https://hakeemo91.github.io/courier-field/privacy/ |
| Google Play, `com.pokoparcel.courierfield` | https://play.google.com/store/apps/details?id=com.pokoparcel.courierfield (not public yet) |
| Closed-test opt-in | https://play.google.com/apps/testing/com.pokoparcel.courierfield |

Contact: mahmoud.ahakeem@gmail.com

## Rogue Avenue (iOS, Unity)

No store listing or pages yet. Create `rogue-avenue/` and `rogue-avenue/privacy/` here before App Store submission.

---

## Old URL → new URL (redirects in front matter)

| Old URL | New URL | Redirect defined in |
|---|---|---|
| https://hakeemo91.github.io/Jewel-Cascade/ | https://hakeemo91.github.io/jewel-cascade/ | `jewel-cascade/index.html` |
| https://hakeemo91.github.io/Jewel-Cascade-Policy/ | https://hakeemo91.github.io/jewel-cascade/privacy/ | `jewel-cascade/privacy/index.html` |
| https://hakeemo91.github.io/Oil-Gas-Calculator/ | https://hakeemo91.github.io/oil-gas-calculator/ | `oil-gas-calculator/index.html` |
| https://hakeemo91.github.io/Oil-Gas-Calculator-Policy/ | https://hakeemo91.github.io/oil-gas-calculator/privacy/ | `oil-gas-calculator/privacy/index.html` |
| https://hakeemo91.github.io/Oil-Gas-Calculator-Support/ | https://hakeemo91.github.io/oil-gas-calculator/support/ | `oil-gas-calculator/support/index.html` |
| https://hakeemo91.github.io/courier-field-privacy/ | https://hakeemo91.github.io/courier-field/privacy/ | `courier-field/privacy/index.html` |

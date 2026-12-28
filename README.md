# public-urls

Public pages for AppDesk Services games: customer support, privacy policy, and terms and conditions. Use these links in Google Play Console, App Store Connect and AdMob.

The links work once GitHub Pages is on (see [Setup](#setup)).

## Blackhole Rampage

| Page | URL |
|---|---|
| Home | https://appdeskservices.github.io/public-urls/blackhole-rampage/site/ |
| Customer Support | https://appdeskservices.github.io/public-urls/blackhole-rampage/site/support.html |
| Privacy Policy | https://appdeskservices.github.io/public-urls/blackhole-rampage/site/privacy-policy.html |
| Terms & Conditions | https://appdeskservices.github.io/public-urls/blackhole-rampage/site/terms.html |

## Snoozlings

| Page | URL |
|---|---|
| Home | https://appdeskservices.github.io/public-urls/snoozlings/site/ |
| Customer Support | https://appdeskservices.github.io/public-urls/snoozlings/site/support.html |
| Privacy Policy | https://appdeskservices.github.io/public-urls/snoozlings/site/privacy-policy.html |
| Terms & Conditions | https://appdeskservices.github.io/public-urls/snoozlings/site/terms.html |

All games: https://appdeskservices.github.io/public-urls/

## Setup

In the GitHub repo, open **Settings → Pages**, choose **Deploy from a branch**, then select **main** and **/ (root)**. Later pushes to `main` update the pages automatically.

## app-ads.txt

AdMob looks for this file at the root of the developer website's domain, for example `https://example.com/app-ads.txt`. The copy in `blackhole-rampage/site/` is in a subfolder, so AdMob will not find it there. Upload it to the root of the domain listed as the developer website in the stores.

## Add another game

1. Copy `blackhole-rampage/site/` to `<game-name>/site/`.
2. Replace the icon, game name, dates and text. Check that the privacy policy matches the data that game really collects.
3. Add the game to the root `index.html` and to this README.

`RELEASE.md` files are ignored by git, because this repo is public and they hold internal notes.

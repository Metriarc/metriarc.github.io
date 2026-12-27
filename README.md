# metriarc.github.io

The public website for Metriarc, published with GitHub Pages at **https://metriarc.org** (metriarc.github.io redirects there).

| Page | Address |
| --- | --- |
| Home | https://metriarc.org |
| Privacy policy | https://metriarc.org/privacy/ |

The privacy policy is the one linked from Google Play and the App Store (including TestFlight).

## What's here

| Path | What |
| --- | --- |
| `index.html` | The home page |
| `privacy/index.html` | The privacy policy for the Metriarc app |
| `assets/site.css` | Shared styles, built only from the design system's tokens: light (Ivory) and dark (Ocean) |
| `assets/tokens.css` | The Metriarc design system's tokens. Generated in the private repo (`shared/design/tokens.css`) and copied here unchanged: don't edit it |
| `assets/logo.svg`, `assets/logo-dark.svg` | The Metriarc logo, for light and dark backgrounds |
| `assets/favicon.svg` | The browser tab icon |
| `assets/Manrope-Variable.ttf` | Manrope, the design system's font, served from this site so pages load nothing from other websites. Licence: `assets/Manrope-licence-OFL.txt` (SIL Open Font License) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without processing them |
| `CNAME` | Tells GitHub Pages to serve the site at metriarc.org. Its DNS is at Cloudflare, set to "DNS only" |

The pages are plain HTML and CSS, with no build step and no tracking or analytics.

## Making changes

1. Edit the HTML files.
2. Open them in a browser to check how they look.
3. Commit and push to `main`. GitHub Pages republishes the site, usually within a minute or two.

When the privacy policy changes, also update its "Last updated" date.

**The app has its own copy of the privacy policy** (Settings > Privacy policy), in the private Metriarc/metriarc
repo at `metriarc-app/lib/settings/privacy_policy.dart`. The two must always have identical wording: change both
together. That repo's test `metriarc-app/test/privacy_policy_test.dart` compares them sentence by sentence.

**Checks before each commit** (`.pre-commit-config.yaml`; set up once with `pre-commit install`):

- when `privacy/index.html` changes, the app's comparison test runs. It needs Metriarc/metriarc checked out next to
  this repo;
- every commit must use the GitHub noreply address, because this repo is public.

## Keeping the policy accurate

The privacy policy describes how the app works today:

- everything stays on the phone, encrypted;
- the Android release build has no internet permission;
- there's no analytics, advertising or crash reporting;
- Android backups are excluded.

If the app changes in a way that affects any of this, for example sync, accounts or crash reporting, update the policy **before** that version is released.

## Contact

ask.metriarc@gmail.com

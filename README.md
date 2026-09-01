# Cpell Forever — site

The public site for the Android game **Cpell Forever**: a landing page and the
privacy policy that Google Play requires at a publicly reachable URL.

This repository is public purely so GitHub Pages can serve it. The game's source
lives in a separate private repository.

The repository name predates the game's rename to *Cpell Forever*; it is only a
URL, and changing it would break the privacy policy link that Google Play has on
file.

- <https://jilcys.github.io/CpellingBee-PrivacyPolicy/>
- <https://jilcys.github.io/CpellingBee-PrivacyPolicy/privacy-policy.html>

## Serving it

Settings ▸ Pages ▸ Build and deployment ▸ Source: *Deploy from a branch*,
Branch: `main`, Folder: `/ (root)`.

`.nojekyll` is present so the files are served exactly as written rather than
being run through Jekyll.

## Editing

The originals live in the game repository under `docs/`. Change them there and
copy across, so the two do not drift.

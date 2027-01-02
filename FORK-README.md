# Shiori fork extension — self-signed releases

This branch (`fork-signing`) is `master` plus the signing identity, kept
off master so the fixes stay upstreamable. Do not merge it into master;
rebase it onto master instead when master moves.

Manifest identity on this branch:
- gecko.id `shiori@javiercejudo.com`
- data_collection_permissions declared
- strict_min_version 140.0 desktop / 142.0 Android
- version: bump before every signed build (AMO will not sign the same
  version twice under this ID). 1.8.0.2 was signed 2 Jan 2027.

## Release for myself
1. `git checkout fork-signing && git rebase master` (resolve manifest
   version conflicts by taking the higher version, then bump).
2. Bump `version` in manifest.json.
3. `npx web-ext lint`
4. `npx web-ext sign --channel=unlisted --api-key=<issuer> --api-secret=<secret>`
   (credentials: addons.mozilla.org -> Developer Hub -> Manage API Keys)
5. Install the signed .xpi from `web-ext-artifacts/` from file:
   Firefox Android via debug menu (About Firefox, tap logo 5x, then
   Install extension from file); desktop via about:addons.

No auto-updates: each release is bump, sign, reinstall from file.

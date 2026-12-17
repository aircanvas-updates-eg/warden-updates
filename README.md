# Warden game updates (حارس الغابة)

Auto-update channel for the **حارس الغابة / Forest Warden** Android app (`com.instinct.warden`).
The app checks this repo on every launch, downloads a newer content bundle in the background and
applies it the next time the app opens. No update button.

## Stable URLs the app reads

- Version: `https://github.com/aircanvas-updates-eg/warden-updates/releases/latest/download/version.txt`
  (a single integer, e.g. `13`)
- Content bundle: `https://github.com/aircanvas-updates-eg/warden-updates/releases/latest/download/game.zip`
  (flat zip: `index.html`, `app.css`, `markup.js`, `game.js`, `style.css`)

`releases/latest` always resolves to the newest non-draft, non-prerelease release, so **every new
release must contain both `version.txt` and `game.zip`**, and `version.txt` must be higher than the
previous one. The app only downloads when the number is greater than what it has installed.

## Publishing a content update

1. Build the bundle: the five files above, zipped flat (no folder inside).
2. Create a release tagged `v<N>` with `version.txt` = N and `game.zip` attached.
   Keep the APK attached too, or leave it only on the release it was built in — the APK link for
   users is pinned per tag: `releases/download/v13/WardenGame-1.0.0.apk`.

## APK

- `com.instinct.warden`, versionName `1.0.0 (content 13)`, versionCode 1, minSdk 21, targetSdk 34.
- Signed with a dedicated keystore (CN=Hares El Ghaba). The keystore is not in this repo; keep it
  safe so future APK builds install over the current one.
- The APK ships content 13 in its assets, so it works offline from the first launch. Updates only
  replace the web bundle, not the APK.

## What is public

This repo is public: anyone with the link can download the game files. Nothing personal is stored
here — no keys, no user data.

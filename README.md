# KMind

The classic code-breaking game: four hidden pegs, six colours, ten guesses.
Two harder versions: five holes, and five holes with eight colours and twelve guesses.
Play against the computer, or let a friend hide the code on the same phone.

## Play on the web
Open the GitHub Pages address: https://qannaq-dev.github.io/KMind/

## Install on Android
Open the **Releases** page of this repo on your phone, under "latest", and tap `KMind.apk`.
Android will ask you to allow installs from your browser the first time.

Every push to `main` builds a new APK automatically (see the Actions tab).
New builds install over the old one and keep your results.

## Play on iPhone
Open the web address in Safari, tap Share, then **Add to Home Screen**.
It then opens full screen like an app and works offline.

## One-time setup of this repo
1. Settings > Pages > Source: **GitHub Actions**.
2. Settings > Secrets and variables > Actions: add `KEYSTORE_B64` and `KEYSTORE_PASSWORD`.
3. Actions tab: re-run the two workflows.

## Editing
The whole game lives in `app/src/main/assets/index.html`. Change it, push, and a new APK and web version are built.
Variants go in the `GAMES` list there: number of holes, colours, rows, and whether a colour may repeat.
Raise `versionCode` in `app/build.gradle.kts` for each release.

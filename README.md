# Volume Booster — build mirror

This repository holds no app code. It exists so the build and the release run on this
account instead of on `Bilal140202`.

- **Source of truth:** `Bilal140202/sound-booster-android` (app id `com.ansaribilal.soundbooster`).
  Every run checks that repository out at the ref you name, so there is one copy of the code.
- **Build:** `.github/workflows/build.yml` runs on every push here and on demand. It builds the
  debug and release APKs, checks the release APK is signed with the app's own key, and uploads them
  as artifacts. Nothing is published.
- **Release:** `.github/workflows/release.yml` builds and publishes a GitHub release here with the
  signed APK and `SHA256SUMS.txt`.

To cut a release: Actions → Release → Run workflow, give the tag (for example `v1.0.6`) and the
source ref (`main`).

## Signing

The same keystore as every earlier release of the app. The keystore is not in this repository; it
arrives as repository secrets:

- `SOUNDBOOSTER_KEYSTORE_B64` — the keystore, base64
- `SOUNDBOOSTER_STORE_PASSWORD`
- `SOUNDBOOSTER_KEY_ALIAS`
- `SOUNDBOOSTER_KEY_PASSWORD`

Both workflows refuse to publish if the APK is unsigned or signed with any key other than the app's
own certificate, so a release here always installs as an update over the installed app rather than
as a second app.

# GLITCH updates

Signed web-layer update bundles for the GLITCH Android app (app.glitch.lucid).
The app checks `android/manifest.json`, downloads the bundle, verifies its SHA-256 and ECDSA P-256 signature, and asks the user to restart.
No source code and no keys live here.

## Android web updates (OTA)

The GLITCH Android app reads `android/manifest.json` from this repository (at most once every 6 hours) and, when a newer web version fits the installed app, downloads the zip named in it, checks it, and asks the user to restart.

Manifest fields:

| field | meaning |
| --- | --- |
| `version` | web version, for example `1.42.1`. Applied only if it is newer than the web version the app runs. |
| `minNative` | lowest Android `versionCode` that may use this bundle. The placeholder `999999` means "nobody". |
| `maxNative` | highest `versionCode` that may use it, or `null` for no limit. |
| `url` | the zip, `android/bundles/<version>.zip`. |
| `sha256` | SHA-256 of the zip, lowercase hex. |
| `sig` | base64 DER ECDSA P-256 signature (SHA-256) over the text `version|sha256|minNative`. The app holds only the public key and refuses a bundle whose signature does not match. |
| `size` | bytes. |
| `excluded` | big folders left out of the zip (for example `voice`); the app copies them from the installed APK. |
| `notes` | optional `{ "he": "...", "en": "..." }` shown in the restart sheet. |

The placeholder `{"version":"0.0.0","minNative":999999}` never applies. Bundles are made and signed by `tools/ota_publish.py` in the GLITCH app repository. Only web files (JS, CSS, HTML, fonts, media) can change this way; anything native needs a store release. The app only sends a normal HTTPS request, so GitHub sees the phone's IP address like any website; nothing personal is sent.

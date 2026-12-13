# atria-office

Atria Office is a virtual office app: a lightweight place for a small team
to see who is around, drop in for a quick chat, and keep a shared presence
without heavy meeting software.

- Web app: https://atria-office.pages.dev/
- Android app: Trusted Web Activity wrapper (this repository,
  `atria-office-android.zip`), package `com.atria.office`.

## What is in this repository

- `atria-office-android.zip` — the Android TWA project (Bubblewrap):
  Gradle project, `twa-manifest.json`, launcher icons and resources.
  Signing keys are intentionally not included.

## Building the Android app

Requirements: JDK 17, Android SDK (platform 36, build-tools 36.1.0),
Node.js for Bubblewrap.

```powershell
cd android-twa
node <bubblewrap-cli> build
```

You will need your own signing keystore; generate one and point Bubblewrap
at it. After building, publish `/.well-known/assetlinks.json` on the web
app origin with your signing certificate fingerprint so the TWA verifies.

## License

MIT

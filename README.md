# Accord

Accord is a free, ad-free, offline music player for Android. It plays the music stored locally on your device — no network playback, no accounts, no tracking.

## Features

- **Local library** — browse and play songs, albums, artists, genres, and playlists from device storage
- **High-resolution audio** — hi-fi playback powered by `hificore`, with lossless / surround format badges (Dolby Atmos, DTS:X, DTS-HD, lossless PCM/FLAC/ALAC, etc.)
- **Spatial audio & codec info** — detailed audio format, sample rate, bit depth, and output device information
- **Lyrics** — embedded and sidecar lyric parsing with a full-screen player view
- **Smart Mixes & DJ** — mood/genre-based mixes and seamless DJ-style transitions generated on-device
- **Modern UI** — Material You–style design with Cupertino widgets, animations, and dynamic color
- **Offline & private** — everything stays on the device

Requires Android 12 (API 31) or newer.

## Download

APKs are published on the [Releases](../../releases) page. Every push to `master` also runs the CI build in [Actions](../../actions).

Release builds use the application ID `uk.akane.accord` when release signing secrets are configured in CI. Otherwise CI falls back to a debug build (`uk.akane.accord.debug`), which can be installed alongside another copy of Accord.

## Building from source

Requirements:

- JDK 21
- Android SDK Platform 36 + build-tools
- Android NDK + CMake 3.22.1 (for the native `hificore` module)

```bash
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

To build a signed release APK locally, provide a keystore and its credentials:

```bash
export ACCORD_KEYSTORE_PATH=/path/to/release.jks
export ACCORD_KEYSTORE_PASSWORD=...
export ACCORD_KEY_ALIAS=...
export ACCORD_KEY_PASSWORD=...
export VERSION_NAME=1.2.3 VERSION_CODE=123
./gradlew assembleRelease
```

GitHub Actions builds the APK automatically on every push to `master`. On `v*` tags it also publishes a GitHub Release with the APK attached:

```bash
git tag v1.0 && git push origin v1.0
```

`VERSION_NAME` is derived from the tag (without the leading `v`) and `VERSION_CODE` from the workflow run number, so each release has a strictly increasing version code. Signed release builds replace the debug fallback when these repository secrets are configured:

- `ACCORD_KEYSTORE_BASE64` — base64-encoded release keystore (`.jks`)
- `ACCORD_KEYSTORE_PASSWORD` — keystore password
- `ACCORD_KEY_ALIAS` — key alias
- `ACCORD_KEY_PASSWORD` — key password

## License

Accord is licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE). Certain restrictions are applied; the app is freeware and does not send your data online.

## Acknowledgements

This project is a continuation of the Accord music player, originally created by **Akane Foundation / AkaneTan** and further maintained by **FoedusProgramme**. It builds on the design and codebase of **Gramophone** by Akane Foundation.

Thanks to everyone who contributed code, fixes, and translations along the way, including:

- AkaneTan / Akane Foundation
- 淡いなつ (lightsummer233)
- Akash Srivastava
- kier
- All other Accord and Gramophone contributors

### Libraries & projects

- [AndroidX Media3 (ExoPlayer)](https://github.com/androidx/media) — playback engine
- [Material Components for Android](https://github.com/material-components/material-components-android)
- [Coil](https://github.com/coil-kt/coil) — image loading
- [Cupertino](Cupertino), [libPhonograph](libPhonograph), and [hificore](hificore) — bundled UI, media library, and hi-fi audio modules from the Accord/Gramophone codebase
- [dlfunc](https://github.com/nift4/dlfunc)
- [HiddenApiBypass](https://github.com/LSPosed/AndroidHiddenApiBypass)
- [LeakCanary](https://github.com/square/leakcanary) (debug builds)

Accord is not affiliated with Apple, Dolby, or DTS. All trademarks belong to their respective owners.

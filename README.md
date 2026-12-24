[🇬🇧English](./README.md)  |  [🇹🇼中文](./README.zh.md)

---

# Chromium for F-Droid

<p>
  <a href="https://f-droid.org/packages/org.chromium.chrome.fdroid/">
    <img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png" alt="Get it on F-Droid" height="70" />
  </a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://f-droid.org/packages/org.chromium.chrome.fdroid/">
    <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/refs/heads/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="70" />
  </a>
</p>

Vanilla Chromium for Android (arm64), built from source by F-Droid with only the changes [F-Droid's Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/) needs. This repository holds the build scripts, the GitHub Actions that test every new version before it is tagged, and the reports behind the decisions ([fdroiddata#3911](https://gitlab.com/fdroid/fdroiddata/-/work_items/3911), [fdroiddata!58624](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/58624)).

This is an **unofficial** build. It is not made, endorsed or supported by Google or the Chromium project. Please report problems in this repository's [issues](https://github.com/AcideFluorhydrique/chromium-fdroid/issues), not to Chromium's bug tracker.

The APK on F-Droid is built and signed by F-Droid. The [Releases](https://github.com/AcideFluorhydrique/chromium-fdroid/releases) here carry copies of those F-Droid-signed APKs.

## What is changed

Only what is needed to build Chromium from free software:

- **microG instead of Google Play services**, from Maven Central, pinned in [`fdroid/microg.lock`](fdroid/microg.lock). The app never uses Play services, even when they are installed.
- **Google Play Core, ML Kit and Impress removed**; the Google classes the code still refers to are signature-only stubs, committed as source in [`fdroid/stubs`](fdroid/stubs) and [`fdroid/stubs-gen`](fdroid/stubs-gen).
- **androidx and other Java libraries** from released versions on Google Maven / Maven Central instead of Google's CIPD snapshots.
- **The toolchain built from source** with Debian's compilers: clang, Rust, GN, Ninja, Node, and the smaller tools the build runs.
- **Small patches** ([`gms_variant.py`](.github/scripts/gms_variant.py)):

  | Patch | Why |
  |---|---|
  | `cast`, `castoff`, `shape`, `status`, `fido` | Code that called Play services APIs microG lacks |
  | `nogms` | Never use Play services, even when installed |
  | `nofre` | No first-run screens: no Terms of Service page, usage and crash reports stay off |
  | `credman` | Passkeys through Android 14+'s Credential Manager, without the Play services version check |
  | `langs` | The in-app language setting works (the APK has every language) |

- **Build settings** like Google's release builds: `dcheck_always_on = false`, `enable_java_asserts = false`, and the real revision in `chrome://version`.

Everything else is upstream Chromium.

## What to expect

- **It is not a privacy-focused fork.** Like upstream Chromium it connects to Google services by default: component updates, the Translate language list, the autofill server, new tab page suggestions, and Google as the default search engine. F-Droid lists these under the [NonFreeNet](https://f-droid.org/docs/Anti-Features/#NonFreeNet) anti-feature.
- **Features that need Google Play services don't work**, for example the built-in password manager and some autofill options. Third-party password managers work through Android's autofill service.
- **Passkeys:** Chromium now hands them to Android's Credential Manager, but password manager apps only accept requests from browsers on their allowlists, which this build is not on yet.
- **arm64 only**, about 350 MB.
- Some settings behave as in every Chromium build, for example the unfinished "Match Android font size" toggle; web text size is set under Settings → Accessibility.

## How new versions are released

[`release.yml`](.github/workflows/release.yml) runs every day:

1. It checks Chrome's Android stable releases. It moves to a new milestone only once most users are on it, and takes every update of the current milestone.
2. For a new version it writes `reports/<version>/` (the files prebuild prunes and the CIPD versions it needs), runs F-Droid's scanner, and builds the whole recipe in `debian:trixie` on GitHub Actions, about 21 hours split into 6-hour jobs.
3. Only when the build passes it tags `v<version>`, with [`fdroid/release.txt`](fdroid/release.txt) holding versionName and versionCode. F-Droid's checkupdates picks up the tag and F-Droid's build server builds it.
4. If anything fails, it opens an issue instead.

Updates usually reach F-Droid a few days after Google's.

## Repository layout

| Path | What it is |
|---|---|
| [`fdroid/build.sh`](fdroid/build.sh) | The whole build, called by the F-Droid recipe's `prebuild:` and `build:` |
| [`fdroid/metadata/`](fdroid/metadata) | A copy of the recipe in fdroiddata |
| [`fdroid/skip-deps.txt`](fdroid/skip-deps.txt), [`replaced-deps.txt`](fdroid/replaced-deps.txt), [`replaced-files.txt`](fdroid/replaced-files.txt) | DEPS the APK doesn't need, and what the build provides itself |
| [`fdroid/scanignore.txt`](fdroid/scanignore.txt) | Files the scanner flags that the build reads, with the reason for each |
| [`reports/`](reports) | Per-version scan and sync reports |
| [`.github/workflows/`](.github/workflows) | `release.yml` (daily), `fdroid-build.yml` (the recipe in Debian), `toolchain-debian.yml`, `scan.yml`, `sync-trim.yml`, and older experiments |

## Building it yourself

**Actions → Try fdroid/build.sh in Debian → Run workflow** (`fdroid-build.yml`) builds a version the same way as F-Droid's build server. `toolchain_from` (as `owner/repo/run_id`) reuses a toolchain from an earlier run and saves about 3 hours; `dry_run` checks prebuild, the scanner and `gn gen` without making an APK.

Locally, with the recipe's `sudo:` packages installed on Debian trixie:

```bash
DEPOT_TOOLS=/path/to/depot_tools ANDROID_NDK=/path/to/ndk fdroid/build.sh prebuild <version> arm64
```
```bash
DEPOT_TOOLS=/path/to/depot_tools ANDROID_NDK=/path/to/ndk fdroid/build.sh build <version> arm64
```

## Reproducibility

Two builds on GitHub Actions from different commits gave byte-identical APKs. Between different machines only the Build IDs of three `.so` files still differ ([#16](https://github.com/AcideFluorhydrique/chromium-fdroid/issues/16)). F-Droid's own check: [verification.f-droid.org](https://verification.f-droid.org/packages/org.chromium.chrome.fdroid/).

## Thanks

To linsui and Licaon_Kter for reviewing and testing, and to the F-Droid community in [fdroiddata#3911](https://gitlab.com/fdroid/fdroiddata/-/work_items/3911).

## License

The scripts in this repository: [BSD 3-Clause](LICENSE). Chromium itself is under the [BSD 3-Clause license](https://chromium.googlesource.com/chromium/src/+/main/LICENSE).

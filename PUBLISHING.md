# Publishing the GBLab APK to the app store

Builds are distributed through **https://appstore.shadowbroker.app** (source:
`github.com/shadowbrok3r/app_store`), slug **`gblab`**, package
`com.kingsofalchemy.gblab`. The phone's "App Store" app installs and updates it.

## Bump the version FIRST — every time

Android only offers an update whose `versionCode` is **strictly greater** than the
installed one, and that number comes from the crate version:

```
versionCode = (1<<24) | (major<<16) | (minor<<8) | patch
```

so `0.1.0` → 16777472 and `0.1.1` → 16777473. **Shipping twice at the same version
is a silent no-op** — the upload succeeds, the phone sees a code that is not
greater, and no update ever appears.

**In this repo the version lives in the WORKSPACE root `Cargo.toml`**, under
`[workspace.package]` — `crates/gblab/Cargo.toml` says `version.workspace = true`.
Bump the root file, not the crate:

```toml
# ~/Documents/Rust/gblab/Cargo.toml
[workspace.package]
version = "0.1.1"     # <- here
```

Order is always: **bump → build → publish.**

## Build

```bash
cd crates/gblab
ANDROID_HOME=$HOME/Android/Sdk \
ANDROID_NDK_HOME=$HOME/Android/Sdk/ndk/28.0.12674087 \
JAVA_HOME=<jdk17> \
  cargo apk2 build --target aarch64-linux-android --release
# APK: <workspace root>/target/release/apk/gblab.apk
```

This app signs with its own keystore (`~/.android/gblab-release.keystore`), unlike
the other apps — that is configured in `crates/gblab/Cargo.toml` and needs no
action at publish time, but the keystore must exist on the build machine.

## Publish

```bash
export AS_URL=https://appstore.shadowbroker.app
export AS_KEY=<admin API key>

scripts/publish-appstore.sh gblab target/release/apk/gblab.apk "what changed"
```

Because the version is workspace-inherited, the script cannot read it from a crate
directory here — pass the **APK path**. The script reads the real `versionCode` out
of the APK with `aapt2`, so a stale build still gets caught; if `aapt2` is not on
`PATH` it falls back to comparing file mtimes.

If you prefer to state the version explicitly:

```bash
AS_VERSION=0.1.1 scripts/publish-appstore.sh gblab target/release/apk/gblab.apk "notes"
```

## Icons and changelog

The script also **extracts the launcher icon** from the APK and uploads it, so the
store and the phone app show it instead of a letter tile. Apps built without an
icon resource (plain `NativeActivity`, no `res/` mipmaps) simply keep the letter
tile — nothing to do.

The notes argument becomes a **changelog entry** in two places: recorded on the
server (`/api/apps/<slug>/changelog`, shown under "Changelog" in the store and the
phone app, and kept even after old APKs are pruned), and prepended to the repo's
`CHANGELOG.md`.

```bash
# also git-commit CHANGELOG.md (and Cargo.toml, in crate-dir mode)
scripts/publish-appstore.sh --commit <slug> <crate-dir> "what changed"

# other flags
--changelog PATH   write somewhere other than the default CHANGELOG.md
--no-changelog     server-side entry only, leave the repo file alone
--no-icon          skip icon extraction
```

## Automatic publishing (GitHub Actions)

`.github/workflows/publish-appstore.yml` builds and publishes the APK on a push to
`main`/`master`, or on demand via *Actions → Publish to app store → Run workflow*.

Before building it asks the store what version it already has; if the **workspace
root** version has not been bumped, the run skips the build and succeeds rather
than failing — nothing new to ship. The habit is unchanged: **bump the root
`Cargo.toml` version, then push.**

Repository secrets used (already set): `AS_URL`, `AS_KEY`,
`ANDROID_KEYSTORE_B64` (base64 of `~/.android/gblab-release.keystore`),
`ANDROID_KEYSTORE_PASSWORD`.

## Notes

- The store keeps the last 5 builds; roll back to any of them from the AppManager
  desktop app.
- Uploads over ~100 MB fail with a Cloudflare `413`. GBLab is ~5.6 MB.

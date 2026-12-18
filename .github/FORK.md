# Fork maintenance

This repository follows `concord-net/FlClash` (formerly `chen08209/FlClash`)
and publishes its own Android arm64 build. `sync-upstream.yaml` merges upstream
`main` daily, tags the fork commit with the upstream release tag, and dispatches
the release build. The dispatch names `$GITHUB_REPOSITORY` explicitly: the sync
adds an `upstream` remote, and an unqualified `gh workflow run` targets that
repository instead.

What this fork owns, and why a merge does not pick it up:

- `.github/workflows/build.yaml` is `merge=ours`, so an upstream sync keeps this
  side. Its check jobs (Dart, plugins, Android unit tests, Rust, Rust core,
  Windows helper) are copied from upstream's workflow; only `build` and `upload`
  are the fork's own: a single Android arm64 artifact (`dart tool/package.dart
  android --arch arm64`), a release published before its assets are uploaded,
  and no Telegram/Homebrew/fdroid/prune steps. A local merge needs the driver:

  ```bash
  git config merge.ours.driver true
  ```

  Because the merge keeps this whole file, upstream's edits to it are dropped:
  toolchain pins (`FLUTTER_VERSION`, `GO_VERSION`, `NDK_VERSION`), the CA bundle
  path and hash, the set of check jobs, and their steps must be carried over by
  hand after each sync. Compare against upstream `build.yaml` each time; Flutter
  must satisfy the `flutter:` constraint in `pubspec.yaml`. The `rust-core` job's
  `CORE_MAX_BYTES` and the release-core build flags (`CFLAGS/CXXFLAGS=-DNDEBUG`,
  `--locked`) also come from upstream: a core that grows past the budget fails
  the release, so carry over both when upstream raises them.

- `.github/release_template.md` is `merge=ours`: one arm64 APK link instead of
  upstream's full platform matrix, pointing at this repository.

- `test/tool/release_contract_test.dart` and `test/tool/publish_test.dart` are
  `merge=ours`: upstream asserts a fifteen-asset matrix and a release announced
  through Telegram/Homebrew/fdroid with prerelease pruning. The fork publishes
  one APK through none of those channels, so its template asserts one asset,
  the matrix group is skipped, and the two workflow-shape checks are skipped.
  The prune/tool logic tests still run and must follow upstream tool changes.

- `android/app/build.gradle.kts` sets `applicationId = "com.follow.clash.homo"`
  so this build installs beside the official app. The `namespace` stays
  `com.follow.clash`, which is where the Kotlin and the manifest live.
  `test/tool/app_identity_test.dart` asserts this fork's application id; upstream
  added that test at v0.9.6 with the official id hardcoded, so keep the fork's
  value there when syncing (the file otherwise follows upstream).
- `lib/common/constant.dart` points `repository` at this fork, which is what
  the in-app update check reads; upstream's other constants follow upstream.
- `.gitmodules` uses HTTPS URLs (Actions checks out over HTTPS) and tracks the
  `concord` submodule that replaced upstream's `core/Clash.Meta`.
- `build_config.yaml` and `pubspec.yaml` are upstream's and merge normally.

Release tags here reuse the upstream tag name but point at the fork's merge
commit, so a tag in this repository never matches upstream's commit for the
same version. Never move or recreate a tag once the release exists.

The `pages` workflow is gated on `github.repository ==
'chen08209/FlClash'` upstream and produces only skipped runs here.

CI does not run `tool/changelog.dart verify`: a fork tag has no
`changelog.json` entry of its own, so `verify` would reject every tag the sync
creates. Release notes fall back to the last 30 commits when the renderer
cannot derive them, which is why `upload` tolerates that failure.

This fork posts no release to Telegram, so `changelog.dart` follows upstream
and keeps only its `render release` target. A failed sync reports in the job
summary and an error annotation: this fork has Issues disabled, so the
workflow cannot open one.

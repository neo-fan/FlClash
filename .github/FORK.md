# Fork maintenance

This repository follows `concord-net/FlClash` (formerly `chen08209/FlClash`)
and publishes its own Android arm64 build. `sync-upstream.yaml` merges upstream
`main` daily, tags the fork commit with the upstream release tag, and dispatches
the release build. The dispatch names `$GITHUB_REPOSITORY` explicitly: the sync
adds an `upstream` remote, and an unqualified `gh workflow run` targets that
repository instead.

## build.yaml

`.github/workflows/build.yaml` is upstream's workflow. `.gitattributes` marks it
`merge=ours`, so the merge keeps this side; a local merge needs the driver:

```bash
git config merge.ours.driver true
```

Only these fork changes sit on top of upstream, so re-apply them after each sync
by comparing with upstream's `build.yaml`:

- `&release` is gated on `github.repository == 'neo-fan/FlClash'`.
- The `build` matrix has one row: `platform: android`, `arch: arm64`; the
  `Setup` step passes `--arch` whenever `matrix.arch` is set.
- The `desktop` job is dropped, and its `fetch-ca`, `setup-go` and
  `install-nasm` anchors are defined where they are first used instead.
- The `upload` job drops the release channels this fork does not have: Homebrew
  push, fdroid push, Telegram post, and prerelease prune; it also drops the
  `package.dart check` step, which expects the full-platform matrix. The release
  itself stays upstream's `softprops/action-gh-release`.
- `Verify changelog` is `if: false`: fork merge commits are not in upstream's
  `changelog.json`.
- Toolchain pins, steps and the `rust-core` budget come from upstream.
  `CORE_MAX_BYTES: 40000000` and the release-core `CFLAGS/CXXFLAGS=-DNDEBUG` +
  `--locked` came from upstream's fix for the concord size budget.

## Fork-owned config

- `android/app/build.gradle.kts` sets `applicationId = "com.follow.clash.homo"`
  so this build installs beside the official app. The `namespace` stays
  `com.follow.clash`, where the Kotlin and the manifest live.
  `test/tool/app_identity_test.dart` asserts this fork's application id.
- `lib/common/constant.dart` points `repository` at this fork, which is what
  the in-app update check reads; upstream's other constants follow upstream.
- `.github/release_template.md` is `merge=ours`: one arm64 APK link instead of
  upstream's full platform table.
- `test/tool/release_contract_test.dart` and `test/tool/publish_test.dart` are
  `merge=ours`: the fork asserts the single APK it ships and skips the matrix
  group and the two release-channel workflow checks the fork does not have;
  the tool logic tests follow upstream.
- `.gitmodules` uses HTTPS URLs and tracks upstream's `concord` submodule.
- `build_config.yaml` and `pubspec.yaml` are upstream's and merge normally.

Release tags here reuse the upstream tag name but point at the fork's merge
commit, so a tag in this repository never matches upstream's commit for the
same version. Never move or recreate a tag once the release exists.

The `pages` workflow is gated on `github.repository == 'chen08209/FlClash'`
upstream and produces only skipped runs here.

A failed sync reports in the job summary and an error annotation: this fork has
Issues disabled, so the workflow cannot open one.

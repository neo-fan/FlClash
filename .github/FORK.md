# Fork maintenance

This repository follows `concord-net/FlClash` (formerly `chen08209/FlClash`)
and publishes its own Android arm64 build. `sync-upstream.yaml` merges upstream
`main` daily and tags the fork commit with the upstream release tag using
`SYNC_TOKEN`. Pushing the tag with a token other than the default `GITHUB_TOKEN`
is what triggers `build.yaml`'s `on.push.tags` release pipeline: pushes made
with `GITHUB_TOKEN` do not start workflows, and a `workflow_dispatch` run is
skipped by the `push`-only release gate.

## Release sync token

`SYNC_TOKEN` is a repository secret holding a fine-grained PAT scoped to this
repository only, with `Contents: Read and write`. Set it with
`gh secret set SYNC_TOKEN`, and rotate it before expiry. Checkout uses
`persist-credentials: false` so the anonymous `upstream` fetch reads the public
upstream repository, and only the two `origin` pushes use `SYNC_TOKEN`.

## build.yaml

`.github/workflows/build.yaml` is upstream's workflow trimmed to the fork's own
Android arm64 pipeline. `.gitattributes` marks it `merge=ours`, so the merge
keeps this side; a local merge needs the driver:

```bash
git config merge.ours.driver true
```

The fork keeps only `version`, `build` and `upload`:

- `version` resolves the tag to the version stamped into the APK; `&release`
  gates it on `github.repository == 'neo-fan/FlClash'`.
- `build` is one Android job (`runs-on: ubuntu-latest`, no matrix) running
  `dart tool/package.dart android --arch arm64`; the other platforms' steps
  (Xcode, llvm-mingw, Impeller, NASM, Windows paths) are dropped and the
  `Setup` step names android and arm64 directly.
- `upload` is upstream's single merged-manifest release through
  `softprops/action-gh-release`, plus `Generate release notes`/`Patch release.md`.
  Its channels drop Homebrew, fdroid, Telegram and prerelease prune, and its
  `needs` is `[ version, build ]`.
- Upstream's check jobs (`dart`, `plugins`, `android`, `rust`, `rust-core`,
  `windows-helper-test`) and `desktop` job are dropped.
- `CORE_MAX_BYTES` and the release-core build flags are not used here; if a
  check job from upstream is ever restored, take upstream's `rust-core` values
  (`40000000`, `CFLAGS/CXXFLAGS=-DNDEBUG`, `cargo build --release --locked`).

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
  group and the workflow-shape checks the fork workflow does not have; the tool
  logic tests follow upstream. `test/tool/android_core_build_test.dart` skips its
  workflow-shape check for the same reason.
- `.gitmodules` uses HTTPS URLs and tracks upstream's `concord` submodule.
- `build_config.yaml` and `pubspec.yaml` are upstream's and merge normally.
- `Verify changelog` (upstream `dart` job) is not present: fork merge commits are
  not in upstream's `changelog.json`.

Release tags here reuse the upstream tag name but point at the fork's merge
commit, so a tag in this repository never matches upstream's commit for the
same version. Never move or recreate a tag once the release exists.

The `pages` workflow is gated on `github.repository == 'chen08209/FlClash'`
upstream and produces only skipped runs here.

A failed sync reports in the job summary and an error annotation: this fork has
Issues disabled, so the workflow cannot open one.

# Release test fixture

This is an intentionally small **native Android 2D** app for the US Release CLI
build → GitHub Release → preview tests. Its truthful custom `build.tech_stack`
is `native_android`. It is not a Spatial SDK, Unity, Godot, or Unreal project.
Do not convert it, add a game engine, add Spatial dependencies, or expand its UI.

- Keep the internal `pico-cli@1.0.1-beta.3` and its matching
  `pico-general-agentic-tools@1.1.1-beta.3` Skill bundle pinned.
- On 2026-12-22, the tester explicitly authorized installing and using the
  catalog-selected public `@picoxr/pico-release-cli-us@0.1.14` for the original
  managed workflow. This supersedes the previous internal-only Release rule.
  Managed Auth and Release were verified `ready`; recheck the catalog when needed.
- Resolve Release through `pico-cli tool list --format json` and the provider
  Skill. When `onPath` is false, use `pico-cli tool exec pico-release <args...>`.
  The separately installed `/opt/homebrew/bin/pico-release-cli-us` is still
  `0.1.14-internal`; do not accidentally substitute it for the managed public
  package. Record the actual package/version in test evidence; public results do
  not independently certify the internal artifact.
- App module: `app`; release build: `./scripts/build-release.sh`.
  Output: `app/build/outputs/apk/release/app-release.apk`.
- All future versions retain the application ID and the same external signing key.
  Signing configuration is outside this repository. Never commit credentials.
- Before first real release, record `versionCode=1`, `versionName=0.1.0`.
  The tested release workflow must perform its own version increment.
  The fixture preparation did not create a GitHub Release or a VibeLab application.
- For TC-05, change `COUNTER_STEP` from `1` to `2`, then have the tested workflow
  increment the version, build, upload, and update the existing application.
- Only run the business release flow when the tester asks. A local build check
  is resource validation, not a passing business test.

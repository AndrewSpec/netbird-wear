# Android client build and versioning

## The two workflows

### `build-debug.yml` — the CI gate

Runs automatically on every pull request and on every push to `main`. It has
three jobs: `build-debug` produces the AAR and a debug APK/AAB, then
`unit-tests` and `instrumented-tests` download that AAR and run against it, the
latter on an emulator.

Its product is a pass/fail signal, plus the `netbird-aar` artifact that the two
test jobs consume. The debug APK it uploads is a convenience for humans; nothing
in CI reads it.

### `build-release.yml` — the signed builds

Produces every release-signed build, in one of three modes chosen by the trigger
or manual inputs.

**Published release** — triggered by `release: published`, which fires for
pre-releases too. It builds the signed APK and AAB and attaches them to the
GitHub release. This is the source of anything that goes to the Play Store.

Release candidates run in this mode: they are ordinary GitHub pre-releases
tagged `vX.Y.Z-rc.N` (for example `v0.6.0-rc.1`, `v0.3.3-rc.2`).

**Rebuild existing release** — triggered by a manual run with `release_tag`
(`gh workflow run build-release.yml --ref main -f release_tag=v1.0.4`). It
resolves the tag to its source commit, builds that tagged source and uploads
the signed APK and AAB back to the existing GitHub release. It never builds
unrelated `main` code.

**Snapshot** — triggered by a manual run with an empty `release_tag` (Actions →
"build release" → "Run workflow", or `gh workflow run build-release.yml --ref
<branch>`). Produces a release-signed build from an arbitrary untagged commit,
uploaded as a 14-day artifact rather than published. The version name anchors
that commit to the last release it descends from, so a build off the
`v0.6.0-rc.1` line reads `v0.6.0-rc.1-snapshot-4d10386`. The optional
`application_id` input builds under a private Managed Google Play application
ID; it is only valid in snapshot mode.

Use it when someone needs a real, installable build of work in progress and you
do not want a public pre-release for it. Every run consumes a version code, so
it is not something to run per pull request.

### Version code

All modes feed the same Play Store listing, so they share one counter: the
version code is `github.run_number + 42` of `build-release.yml` in this fork.
GitHub hands that number to the run and it only ever grows, whichever branch,
tag or trigger started it.

Upstream uses `run_number + 41`. The fork's Actions history was reset during
fork migration while published `v1.0.4` already has version code 42, so `+41`
would mint a duplicate 42 on the first run here. The `+42` baseline preserves
monotonic version codes.

- Do not rename `build-release.yml`: the run number restarts at 1 for a new
  file name, which would send version codes backwards.
- Re-running a run keeps its number. A build that already reached the Play Store
  has to be repeated as a new run, not re-run.

---

## Differences

| | `build-debug` | `build-release` (release) | `build-release` (rebuild) | `build-release` (snapshot) |
|---|---|---|---|---|
| Trigger | `pull_request`, `push` → `main` | `release: published` | `workflow_dispatch` with `release_tag` | `workflow_dispatch` without `release_tag` |
| Build type | debug | release | release | release |
| **Version name** | `ci-<sha>` | the release tag verbatim (`v0.5.0`, `v0.6.0-rc.1`) | the `release_tag` verbatim | `<tag>-snapshot-<sha>` |
| **Version code** | `9999` (fallback from `version.properties`) | `run_number + 42` | `run_number + 42` | `run_number + 42` |
| **Signing key** | default Android debug keystore | Play upload keystore (`gplay.keystore`) | Play upload keystore (`gplay.keystore`) | Play upload keystore (`gplay.keystore`) |
| **Firebase Crashlytics + Analytics** | **absent** | present if `GOOGLE_JSON` is configured, otherwise absent | present if `GOOGLE_JSON` is configured, otherwise absent | present if configured; absent under a custom application ID |
| Runs tests | yes (unit + instrumented) | no | no | no |
| Artifact | `debug-artifacts-<name>`, 3 days; `netbird-aar`, 1 day | attached to the GitHub release | attached to the existing GitHub release | `<tag>-snapshot-<sha>`, 14 days |
| Permissions | `contents: read` | `contents: write` | `contents: write` | `contents: write` |

`<sha>` is the short commit hash of the `android-client` repository, not of the
submodule.

`<tag>` is the nearest release tag in the built commit's ancestry, as reported by
`git describe --tags --abbrev=0` — the closest tag walking back through the
commit graph, not the most recent tag by date. A branch that forked before a tag
was cut therefore reports the older tag, and merging `main` into it moves the
name forward.

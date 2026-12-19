# source-engine-v34android-build

Public CI-only repository for the **private** `venomxtreme-cs/source-engine-v34android`
(Source Engine 2007 / v34 Android port).

- Holds one workflow: `.github/workflows/build.yml` (manual `workflow_dispatch` only).
- Checks out the private source with the `V34_PAT` secret (fine-grained PAT,
  Contents: Read on `source-engine-v34android`).
- Builds engine + APK on the runner, verifies the signature, prints size and
  sha256, then deletes the output.
- **No APK is published here**: no `actions/upload-artifact`, no releases.
  Nothing downloadable from Actions or Releases.

## Setup

Add repository secret `V34_PAT` in Settings -> Secrets and variables -> Actions.

## Run

Actions -> `build-v34` -> Run workflow -> pick `arm64-v8a` or `armeabi-v7a` and
the private ref (default `main`).

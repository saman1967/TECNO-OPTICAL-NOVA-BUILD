# TECNO OPTICAL NOVA BUILD

Public GitHub Actions build controller for the **private** TECNO OPTICAL ERP source repository.

## What it builds

- Android: release APK
- Windows: complete x64 runtime ZIP containing the EXE, Flutter runtime DLLs, and asset files

The ERP source code is cloned during the workflow and is not copied into this public repository.

## Required repository secret

In this repository, open **Settings → Secrets and variables → Actions → New repository secret**.

Create:

- Name: `SOURCE_REPO_TOKEN`
- Value: a GitHub fine-grained personal access token with **Contents: Read-only** access to the private `saman1967/TECNO-OPTICAL-ERP` repository.

Do not paste the token into workflow files, source files, or chat. Do not use a token with broader permissions than required.

## Build source

The workflow currently builds branch `integrate/v3-license` from `saman1967/TECNO-OPTICAL-ERP`.

## Run a build

1. Open the **Actions** tab.
2. Select **TECNO OPTICAL NOVA Build**.
3. Select **Run workflow** and confirm.
4. Open the completed run and download the Android APK and Windows ZIP from **Artifacts**.

## Publish a GitHub Release

After a successful workflow run, push a version tag such as `v1.0.0` to this repository. The workflow will build both platforms and attach the APK and Windows ZIP to a GitHub Release.

## Important

- A Windows Flutter EXE must be distributed with its runtime DLLs and data folder. Use the Windows ZIP, not the EXE by itself.
- The V3 license integration branch is still a draft integration. Do not treat the generated binaries as production-ready until both builds and live license registration, admin approval, and verification have been tested.
- Keep Supabase service-role keys, signing keys, private keys, and GitHub tokens out of this public repository.

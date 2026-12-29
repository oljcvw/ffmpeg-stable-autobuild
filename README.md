# FFmpeg Stable Non-Free Autobuilds (Windows x64)

Automated static, portable Windows x64 (`win64`) **non-free** release builds of [FFmpeg](https://ffmpeg.org) compiled with [GitHub Actions](https://github.com/features/actions) and [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds).

> **Licensing Notice:** These builds include `--enable-nonfree` (`libfdk-aac`) alongside GPL libraries and **cannot legally be redistributed**. Keep this repository private for personal use. If you only need standard GPL builds, download official releases directly from [FFmpeg-Builds/FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases).

## What's Included

* **Binaries:** `ffmpeg.exe`, `ffprobe.exe`, and `ffplay.exe`
* **Linking:** Static portable executables (`--disable-shared`, verified to contain no `.dll` dependencies)
* **Target:** Windows x64 (`win64`) targeting Windows 10 22H2+ (Windows 7+ with UCRT)
* **Verified key modules:**
  * `libfdk-aac` (Fraunhofer FDK AAC — non-free)
  * `schannel` (Windows native TLS for HTTPS/network streams)
  * `libxml2`, `zlib`, `libsrt` (DASH manifests, compression, SRT streams)
  * `libmp3lame`, `libvorbis`, `libopus` (plus the full `FFmpeg-Builds` GPL codec suite)

## Version Tracking

The workflow queries official stable tags directly from [`FFmpeg/FFmpeg`](https://github.com/FFmpeg/FFmpeg) (building the exact release tag via `GIT_BRANCH_OVERRIDE`, e.g., `n9.1`) and tracks a pinned commit of [`FFmpeg-Builds/FFmpeg-Builds`](https://github.com/FFmpeg-Builds/FFmpeg-Builds) in the `helpers` git submodule.

A version check runs automatically when:
* **Weekly schedule:** Sundays at `11:07 UTC`
* **Repository starred** (`watch: started`)
* **New issue opened** (`issues: opened`)
* **Manual dispatch** (`workflow_dispatch`, with `force_build` and `no_release` toggles)

A build only starts if no GitHub Release exists yet for `<ffmpeg-version>-nonfree-<helpers-short-sha>` (unless `force_build` is enabled manually).

## Notifications

* **New FFmpeg releases:** Automatically opens a GitHub Issue (`New FFmpeg <version>`) assigned to the repository owner once per version. Optionally sends an email via Gmail SMTP if `NOTIFY_EMAIL` and `SMTP_APP_PASSWORD` repository secrets are configured.
* **Dependency & toolchain updates:** [Dependabot](.github/dependabot.yaml) opens weekly PRs for both `github-actions` and the `helpers` submodule so upstream changes can be reviewed before merging.

## Setup

1. Add the build recipes submodule (if setting up from scratch):
   ```bash
   git submodule add [https://github.com/FFmpeg-Builds/FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds) helpers

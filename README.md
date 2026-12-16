# BugOS build runner

This repository contains public build orchestration only. The ROM source stays
in private `trkai/bugosrom`, checked out into `src` on a temporary runner without
persisting checkout credentials. Run **Build BugOS** with `rom_url`; the existing
optional `job_id` input is preserved.

Targets: Android 17 China full stock OTA ZIPs, Virtual A/B, EROFS.
Codename, partition groups and capacities are read from the stock ROM.
The workflow downloads the base once and calls `build-ota.sh … full`, producing
Hybrid and OTA ZIPs with the same release/sequence. Both checksums are verified
before both ZIPs are uploaded directly to GoFile. There are no GitHub Actions
artifact uploads or Google Drive intermediate uploads.

Only the two ROM ZIPs are uploaded. Source, signing files
and the detailed build log are not uploaded. The detailed build log is kept in
the temporary runner directory, excluded from public build output and removed
during cleanup. Before cleanup, `Send full build log privately` runs even after
build failure and sends the complete captured build output as
`bugos-build-<run_id>.log.gz` to the configured Telegram owner through the Worker.
Known credentials are redacted first; the file is not truncated to a tail and
is never uploaded to public artifacts or GoFile. Log-delivery failure does not
change the build result. A terminated runner cannot deliver its temporary files.
Public build output reports fixed stage names, elapsed time and
workspace free space every 15 seconds. Raw source/patch diagnostics are never
forwarded as progress labels. Failures report the exit code only.

## Repository Secrets

Configure these in **this repository**, not the private source repository:

| Name | Value |
| --- | --- |
| `SOURCE_REPO_TOKEN` | Existing token with read access to contents of `trkai/bugosrom` |
| `BUGOS_OTA_PRIVATE_KEY` | Existing OTA signing private key, PEM |
| `BUGOS_OTA_CERTIFICATE` | Matching OTA certificate, PEM |
| `BUGOS_APK_KEYSTORE_BASE64` | Existing APK signing `.p12`, encoded as base64 |
| `BUGOS_APK_KEYSTORE_PASSWORD` | Password of that APK keystore |
| `GOFILE_TOKEN` | Existing optional GoFile token |
| `TELEGRAM_BOT_TOKEN` | Existing authorization token for the notification Worker |

Reuse release signing keys across builds. No new keys are generated in CI.
Variable `BUGOS_OTA_CHANNEL` can be `trial` or `stable` (default `trial`).

Large downloads, SDK, OTA tools, intermediate builds and release ZIPs live in
`.bugos-ci/` on the expanded workspace volume. They must not use `RUNNER_TEMP`,
which remains on the small root filesystem needed by runner logs. Root reserves
12 GiB for installed system dependencies and Actions services. The downloader
prints available space and stops before downloading if its filesystem has less
than 25 GiB free.

The existing Worker start/success/failure events are retained. Success keeps
`download_url` for Hybrid and adds `hybrid_download_url`, `ota_download_url`, and
`build_sequence`. `device_name` comes from the Hybrid ZIP's `META-INF/Data/DeviceName`,
resolved by the private source's `getname.sh` from ROM marketname / regional device
aliases. The Worker renders separate Hybrid and OTA download buttons.

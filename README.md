# BugOS build runner

This repository contains public build orchestration only. The ROM source stays
in private `trkai/bugosrom`, checked out into `src` on a temporary runner without
persisting checkout credentials. Run **Build BugOS** with `rom_url`; the existing
optional `job_id` input is preserved. Select `source_branch` in BugOS Admin or
the manual workflow to build the private `test` (default) or `main` source.
The workflow itself runs on `main`. The separate OTA publication workflow
continues to use `main`.

Targets: Android 17 China full stock OTA ZIPs, Virtual A/B, EROFS.
Codename, partition groups and capacities are read from the stock ROM.
Select `build_mode` in BugOS Admin or the manual workflow on either branch.

- **Hybrid + OTA** (`full`, default) produces two ZIPs with the same release and sequence.
- **Chỉ Hybrid** (`hybrid`) produces only the flashable ZIP. It keeps future update
  support and skips payload generation, OTA upload and OTA registration.

The workflow downloads the base once and verifies the selected ZIPs and
their checksums before uploading them directly to GoFile. There are no GitHub Actions
artifact uploads or Google Drive intermediate uploads.

BugOS Admin saves the Hybrid link as a draft, with signed OTA metadata and the OTA link for full builds. Building a ROM
uses read-only repository access. Only an approved action updates the OTA feed.
Source, signing files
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

## Phát hành OTA

1. Chạy **Build BugOS** trên `main` với **Hybrid + OTA**. Sau khi tải hai ZIP lên GoFile, workflow
   ký thông tin OTA và lưu vào **Kho ROM**. Điện thoại chưa nhận thông báo.
   Kiểm tra bản build trên máy thử trước khi phát hành.
2. Trong **BugOS Admin → Kho ROM**, chọn bản build, nhập ghi chú và bấm
   **Phát hành OTA**. Xác nhận đúng máy, kênh và mã build. Khi trạng thái
   chuyển sang **Đã phát hành OTA**, máy cùng kênh có thể nhận thông báo.
   **Đăng lên web** và **Gỡ khỏi web** chỉ thay đổi danh sách tải trên web.
3. Máy có trình cập nhật mới và đã kích hoạt sẽ kiểm tra khoảng 6 giờ một lần
   khi có mạng. Có thể chọn **Kiểm tra cập nhật** để kiểm tra ngay. Máy cũ
   cần cài bản có trình cập nhật mới bằng ZIP trước.
4. Nhấn thông báo để xem phiên bản, dung lượng ZIP và ghi chú. Nút **Tải xuống**
   mở trang GoFile trong trình duyệt. Tải xong, quay lại trình cập nhật, nhấn
   **Chọn gói ZIP trên máy** và chọn ZIP OTA để xác minh trước khi cài đặt.

### Thu hồi OTA

Mở **BugOS Admin → Kho ROM**, chọn bản đang phát hành, nhấn **Thu hồi OTA**
và xác nhận mã build cùng kênh. Chờ trạng thái **Đã thu hồi OTA**. Máy gỡ
thông báo khi kiểm tra thành công sau khi dữ liệu mới đã cập nhật. Thao tác này
giữ nguyên ZIP trên GoFile, danh sách tải trên web và các bản đã cài.
Bạn có thể **Phát hành lại OTA** nếu chưa có bản mới hơn trong cùng kênh.
BugOS Admin lưu mã phiên bản cao nhất theo từng máy và kênh để chặn hạ cấp.

### Đồng bộ

Workflow phát hành nhận mã yêu cầu từ BugOS Admin. Nó lấy thông tin đã ký
từ Worker, kiểm tra chữ ký, mã build, kênh và đường dẫn rồi cập nhật
`ota/<channel>/<codename>/latest.json`. Khi thu hồi, workflow kiểm tra đúng
lần phát hành trước khi xóa tệp này. Các thao tác đều trả kết quả về Kho ROM.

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

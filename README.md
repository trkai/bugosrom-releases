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

GitHub drafts contain signed OTA metadata and the GoFile download page for the
OTA ZIP. Both ROM files stay on GoFile. Source, signing files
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

1. Chạy **Build BugOS** trên `main`. Sau khi build thành công, mở **Summary**
   và lưu mã bản nháp bên cạnh tên máy, mã build và kênh. Bản nháp chưa gửi
   thông báo. Kiểm tra ZIP trên máy thử trước khi phát hành.
2. Trong **BugOS Admin → Kho ROM**, chọn bản build, nhập ghi chú và bấm
   **Phát hành OTA**. Xác nhận đúng máy, kênh và mã build. Khi trạng thái
   chuyển sang **Đã phát hành OTA**, máy cùng kênh có thể nhận thông báo.
   **Đăng lên web** và **Gỡ khỏi web** chỉ thay đổi danh sách tải trên web.
   Nếu cần chạy thủ công, mở [Phát hành OTA](https://github.com/trkai/bugosrom-releases/actions/workflows/publish-ota.yml)
   trên `main`, nhập mã bản nháp và ghi chú, để trống trường `target`.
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
GitHub giữ mã phiên bản đã thu hồi trong `withdrawn.json` có chữ ký để
ngăn phát hành nhầm bản cũ hơn.

### Lưu ý

Workflow chỉ nhận bản nháp tạo bởi quy trình này. Mỗi máy và kênh có một tệp
`ota/<channel>/<codename>/latest.json` đã ký. Mã build phải tăng. Nếu GitHub
đã công bố bản phát hành nhưng chưa ghi được tệp, hãy chạy lại cùng mã bản nháp.
Không bấm Publish release trực tiếp trong Releases vì thao tác đó không cập nhật
tệp cho điện thoại. Kiểm tra liên kết GoFile trong Summary trước khi phát hành.
Bản nháp cũ thiếu liên kết GoFile cần được tạo lại bằng **Build BugOS**.
Có thể xóa bản nháp chưa dùng trong Releases.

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

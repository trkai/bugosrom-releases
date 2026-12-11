# BugOS — HyperOS 4 ROM

ROM mod cho Xiaomi HyperOS 4 / Android 17. Source build được giữ **private**;
repo này chỉ chứa workflow build và link tải.

## Tải ROM

👉 Link tải được gửi qua **kênh Telegram của BugOS**.

Repo này không host file ROM; ROM được build tự động rồi up lên GoFile.

## Thiết bị hỗ trợ

- Redmi Turbo 4 Pro — `annibale` / `onyx`

## Hướng dẫn flash

1. Tải file `.zip`
2. Giải nén
3. Chạy `Windows_FastbootInstall.bat`
4. Chọn `N` nếu muốn giữ dữ liệu, `Y` nếu muốn clean flash

## Lưu ý

- Bootloader phải mở
- Backup dữ liệu trước khi flash
- Không chịu trách nhiệm nếu brick hoặc mất dữ liệu

## Build

Maintainer bấm **Actions → Build BugOS → Run workflow**.
Workflow checkout source private bằng `SOURCE_REPO_TOKEN`, build, lưu artifact tạm.
Maintainer tải artifact, up GoFile, rồi gửi link qua Telegram. Không có source
nào trong repo này.

<div align="center">

  <img src="assets/logo.jpg" alt="UnlockCore Logo" width="128" />

  # UnlockCore

  **Trình quản lý thư viện & chuẩn bị dữ liệu Steam gọn nhẹ, an toàn cho Windows x64**

  <p>
    <a href="https://github.com/kiyotec/unlockcore-downloads/releases/latest"><img src="https://img.shields.io/github/v/release/kiyotec/unlockcore-downloads?style=for-the-badge&color=007acc" alt="Release" /></a>
    <a href="https://github.com/kiyotec/unlockcore-downloads/releases/latest"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-blue?style=for-the-badge&logo=windows" alt="Platform" /></a>
    <a href="https://github.com/kiyotec/unlockcore-downloads/releases/tag/v0.6.5"><img src="https://img.shields.io/badge/Version-v0.6.5-10b981?style=for-the-badge" alt="Version" /></a>
  </p>

  <p>
    <a href="https://github.com/kiyotec/unlockcore-downloads/releases/latest/download/UnlockCore-Windows-x64.zip"><b>Tải bản mới nhất (ZIP)</b></a> •
    <a href="https://github.com/kiyotec/unlockcore-downloads/releases/latest"><b>Trang phát hành (Latest)</b></a> •
    <a href="https://github.com/kiyotec/unlockcore-downloads/releases"><b>Tất cả phiên bản</b></a>
  </p>

</div>

---

## Giới thiệu

**UnlockCore** là ứng dụng desktop Windows x64 giúp tìm kiếm, quản lý thư viện và chuẩn bị dữ liệu Steam an toàn ngay trên máy:

- **Không cần đăng nhập, không backend, không giới hạn lượt:** Toàn bộ thư viện cá nhân được lưu cục bộ tại `%LOCALAPPDATA%\UnlockCore\local-library.json`.
- **Danh mục tích hợp sẵn:** Hỗ trợ 62.561 AppID / 58.072 tên game, tìm kiếm nhanh theo tên, AppID hoặc link Steam.
- **Triển khai có journal & hoàn tác an toàn:** Backup loader cũ trước khi thay thế, kiểm tra SHA-256 từng tệp, không ghi đè tệp khác của công cụ khác và hỗ trợ khôi phục lại trạng thái Steam ban đầu.

---

## Tính năng chính

### 1. Thêm game & Kiểm tra tương thích
- Kiểm tra kiến trúc PE x64 (`steamui.dll`, `steamclient64.dll`) trước khi triển khai, tránh lỗi không tương thích bản Steam 32-bit.
- Parse dữ liệu Lua theo grammar an toàn, kiểm tra cấu trúc manifest và chữ ký metadata `steam-monitor` trước khi áp dụng.
- Tự động đóng gói lại nhật ký thao tác trong `.slk-rebuild` để khôi phục bất kỳ lúc nào.

### 2. Cập nhật dữ liệu game & OnlineFix
- Theo dõi phiên bản BuildID / depot của game và hỗ trợ cập nhật dữ liệu mới có kiểm tra đối chiếu tệp thực thi.
- Tab **OnlineFix** chỉ đề xuất cài đặt khi gói đã được kiểm tra tương thích nền tảng, kèm cơ chế backup và hoàn tác.

### 3. Tự động kiểm tra cập nhật
- Từ bản `0.6.1` trở lên, ứng dụng tự kiểm tra bản phát hành mới tối đa 1 lần/ngày.
- Cập nhật ngay trong ứng dụng qua **Cài đặt → Kiểm tra cập nhật → Cập nhật và mở lại** (kiểm tra SHA-256 gói ZIP và giữ nguyên thư viện local).

---

## Tải về & Hướng dẫn sử dụng

### Đang dùng bản `0.6.1` – `0.6.4`
1. Mở **Cài đặt → Kiểm tra cập nhật**.
2. Chọn **Cập nhật và mở lại**.
3. Ứng dụng sẽ tự tải bản mới nhất, xác minh SHA-256 và khởi động lại với toàn bộ thư viện được giữ nguyên.

### Tải mới hoặc cài thủ công
1. Tải gói mới nhất: [UnlockCore-Windows-x64.zip](https://github.com/kiyotec/unlockcore-downloads/releases/latest/download/UnlockCore-Windows-x64.zip) (hoặc xem tại [trang phát hành mới nhất](https://github.com/kiyotec/unlockcore-downloads/releases/latest)).
2. Giải nén toàn bộ file vào một thư mục mới rồi mở **UnlockCore.exe** (đã kèm sẵn .NET Runtime).
3. Nếu máy báo thiếu WebView2, chạy **MicrosoftEdgeWebview2Setup.exe** đi kèm trong gói rồi mở lại app.
4. Đóng Steam hoàn toàn trước khi bấm **Thêm game / Chuẩn bị và kiểm tra**.

---

## Thay đổi mới — v0.6.5

- Cập nhật engine (sửa lỗi `steamui.dll` unload / `Failed to load steamui.dll`).
- Ưu tiên mirror `cdn.jsdelivr.net` khi tải metadata tương thích để giảm thời gian chờ.
- Bổ sung kiểm tra PE x64 đối với `steamui.dll` và `steamclient64.dll` trước khi triển khai.

[Chi tiết phát hành v0.6.5 và SHA-256](https://github.com/kiyotec/unlockcore-downloads/releases/latest)

---

## Yêu cầu hệ thống

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Steam Client:** Bản 64-bit (cài đặt riêng)

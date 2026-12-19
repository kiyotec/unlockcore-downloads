# UnlockCore

**Bản hiện tại: v0.6.4 — khôi phục toàn bộ logic và giao diện v0.6.2.**

**[Tải UnlockCore v0.6.4 cho Windows x64](https://github.com/kiyotec/unlockcore-downloads/releases/download/v0.6.4/UnlockCore-Windows-x64.zip)**

## Đang dùng v0.6.3

1. Mở **Cài đặt → Kiểm tra cập nhật**.
2. Chọn **Cập nhật và mở lại**.
3. App mở lại sẽ hiển thị **v0.6.4**, với logic và giao diện như v0.6.2.

Số phiên bản 0.6.4 giúp updater của v0.6.3 chấp nhận bản khôi phục. Không cần hạ phiên bản thủ công. Thư viện và cài đặt được giữ lại; giữ nguyên thư mục `%LOCALAPPDATA%\UnlockCore`.

Ứng dụng tự kiểm tra bản mới tối đa một lần/ngày. Nếu chưa thấy thông báo, hãy bấm **Kiểm tra cập nhật** thủ công. Người dùng v0.6.1 và v0.6.2 cũng có thể nhận v0.6.4 trên cùng kênh cập nhật.

## Tải mới hoặc cài thủ công

1. Tải ZIP và giải nén toàn bộ vào một thư mục mới.
2. Mở **UnlockCore.exe**.
3. Nếu máy báo thiếu WebView2, chạy **MicrosoftEdgeWebview2Setup.exe** trong gói rồi mở lại app. Bộ cài này do Microsoft ký và cần kết nối mạng.
4. Nếu chuyển từ một thư mục app cũ, đổi shortcut để lần sau mở đúng EXE mới.

Thư viện lưu tại `%LOCALAPPDATA%\UnlockCore\local-library.json`. Không xóa AppData khi cập nhật. Để dự phòng, có thể sao lưu thư mục dữ liệu này trước khi cài thủ công.

## v0.6.4 — 19/12/2026

- Dùng nguyên mã xử lý và giao diện v0.6.2, tăng số phiên bản để đưa bản khôi phục tới người đang ở v0.6.3.
- Đã đối chiếu 65 file nguồn chạy app và 10 file giao diện production với v0.6.2.
- 326 kiểm tra qua; có thử updater v0.6.3 thay EXE, mở lại v0.6.4 và giữ thư viện trong fixture cô lập.
- Giữ nguyên các giới hạn của v0.6.2; không công bố bản này sửa lỗi tải game 0 B hoặc bổ sung tính năng game mới.

**[Chi tiết phát hành và SHA-256](https://github.com/kiyotec/unlockcore-downloads/releases/tag/v0.6.4)**

## Bản gốc v0.6.2

[Gói v0.6.2 nguyên bản](https://github.com/kiyotec/unlockcore-downloads/releases/download/v0.6.2/UnlockCore-Windows-x64.zip) và [ghi chú v0.6.2](https://github.com/kiyotec/unlockcore-downloads/releases/tag/v0.6.2) vẫn được giữ để đối chiếu hoặc tải thủ công.

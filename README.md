# Điểm danh Poly

Tiện ích Chrome / Edge cho giảng viên FPT Polytechnic dùng **gv.poly.edu.vn**.

- Mỗi lần mở gv.poly là tự cập nhật điểm danh các lớp đang dạy
- Lọc sinh viên **đã quá / sắp quá / cảnh báo** theo % vắng và số buổi còn được nghỉ
- Nhắc điểm danh khi đến giờ dạy và khi sắp hết ca
- Xuất lịch dạy + coi thi ra file `.ics` (Google Calendar, Outlook), xuất CSV
- Nút **⬆ Cập nhật** một chạm khi có bản mới

👉 **Trang cài đặt:** https://huyhoa308.github.io/diem-danh-poly/

## Cài đặt (Windows)

1. Tải [`CaiDat.bat`](https://huyhoa308.github.io/diem-danh-poly/CaiDat.bat) và chạy (Windows cảnh báo thì chọn *More info → Run anyway*).
2. Trong trang `chrome://extensions` vừa mở: bật **Chế độ dành cho nhà phát triển**.
3. Bấm **Tải tiện ích đã giải nén**, dán đường dẫn (đã chép sẵn) bằng `Ctrl+V`, Enter, **Chọn thư mục**.

Cài thủ công: tải [zip](https://codeload.github.com/huyhoa308/diem-danh-poly/zip/refs/heads/main), giải nén ra thư mục cố định rồi làm bước 2–3.

## Riêng tư

Extension chỉ **đọc** dữ liệu từ gv.poly.edu.vn bằng phiên đăng nhập của bạn và lưu trong trình duyệt trên máy bạn. Không có máy chủ trung gian.

## Phát hành bản mới

Tăng `version` trong `manifest.json` rồi đẩy lên nhánh `main`. Extension của mọi người tự thấy bản mới (kiểm tra 6 giờ/lần, hoặc bấm vào số phiên bản) và cập nhật bằng một chạm.

---
Tiện ích không chính thức, không liên kết với FPT Polytechnic.

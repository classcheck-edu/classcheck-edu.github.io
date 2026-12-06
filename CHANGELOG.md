# Changelog

## 1.1.0 — Sync with CCS 3.15.2 / Đồng bộ với CCS 3.15.2

**EN**
- Updated the shared web app from CCS 3.9.2 to CCS 3.15.2: UI/UX overhaul, zero-trust audit hardening, 3-state device Unlock button, fix for expired REVOKED unlock deadlock and exam-ban history contrast.
- Still neutral: no lecturer-specific URL, name or ID. The backend must be updated to the matching CCS 3.15.2 code.

**VI**
- Cập nhật web dùng chung từ CCS 3.9.2 lên CCS 3.15.2: đại tu giao diện, tăng cường bảo mật theo kiểm toán zero-trust, nút Mở khóa thiết bị 3 trạng thái, vá lỗi kẹt mở khóa REVOKED hết hạn và độ tương phản lịch sử cấm thi.
- Vẫn trung lập: không chứa URL, tên hay ID riêng của giảng viên. Backend cần cập nhật theo bản CCS 3.15.2 tương ứng.

## 1.0.0 — First public release / Bản phát hành công khai đầu tiên

**EN**
- Shared web app for lecturers and students: GPS attendance, rotating PIN/QR, per-class attendance rules, roster sync.
- Each lecturer runs on their own Google Sheet + Apps Script backend (`code1.0.0.text`, `sync.txt`); the web app holds no lecturer-specific URL, name or ID.
- Based on CCS 3.9.2.

**VI**
- Web dùng chung cho giảng viên và sinh viên: điểm danh GPS, PIN/QR xoay vòng, quy tắc điểm danh theo lớp, đồng bộ danh sách.
- Mỗi giảng viên chạy trên Google Sheet + backend Apps Script riêng (`code1.0.0.text`, `sync.txt`); web không chứa URL, tên hay ID riêng của giảng viên nào.
- Dựa trên CCS 3.9.2.

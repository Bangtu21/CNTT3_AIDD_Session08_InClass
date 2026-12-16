# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là chị Linh (người giữ quỹ của nhóm), mình muốn chạy lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund` trên dữ liệu thật hiện có (`data/ledger.json` và `data/members.json`), mức quỹ `MONTHLY_DUES` (`100.000 đ`).

1. `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0 (gộp nhiều lần nộp và so tên qua samePerson nên "bình " + "Bình" đủ 100.000 đ; khoản chi -120.000 đ của Linh không trừ vào phần nộp; bỏ qua An đã rời nhóm; theo thứ tự data/members.json).
2. `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0 (khoản chi -80.000 đ của Linh không trừ vào phần nộp; chỉ xét active lúc chạy lệnh, không tính ngày rời nhóm).
3. `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0 (không chuyển 50.000 đ nộp dư tháng 11 của Linh sang tháng sau).
4. `node src/app.js unpaid` → in lỗi ở stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1 (thiếu đối số tháng).
5. `node src/app.js unpaid 2026-13` → in lỗi ở stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1 (đọc qua parseMonth, tháng sai dạng hoặc ngoài 01–12).
6. `git status --short -- data/` → không có đầu ra sau khi chạy các lệnh trên (không ghi sửa data/ledger.json và data/members.json) → mã thoát 0.
7. Phần cũ không đổi: `npm test` → 6 test cũ (cùng các test mới) qua hết, mã thoát 0; `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.

## Ngoài phạm vi
- Tự gửi tin nhắn nhắc cho thành viên.
- Ghi hay sửa sổ quỹ (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư của tháng trước sang tháng sau.
- Tính theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.

# Chưa nộp quỹ Implementation Plan

> Thực hiện tuần tự Task 1 → Task 3. Theo `AGENTS.md`, agent không tự lưu commit: xong mỗi task thì chạy kiểm tra và dừng để Nam đọc diff.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang hoạt động chưa nộp đủ quỹ tháng kèm số tiền còn thiếu để chị Linh nhắn nhắc.

**Architecture:** Tách logic tính toán và định dạng dòng vào `src/dues.js` (`unpaidLines(entries, members, month)`), tái sử dụng các hàm có sẵn trong `src/`. `src/app.js` chỉ đọc đối số qua `parseMonth`, nạp dữ liệu chỉ đọc, in kết quả và đặt mã thoát.

**Tech Stack:** Node.js (CommonJS, `node:test`, `node:assert`, `node:child_process`), không cài thêm gói npm.

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); không cài thêm gói npm.
- Tính toán đặt trong `src/dues.js`; `src/app.js` chỉ nối lệnh, đọc đối số, in và đặt mã thoát.
- Dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `loadEntries`, `loadMembers`, `entriesOfMonth` có sẵn; không viết hàm trùng.
- Lỗi in bằng `console.error`, mã thoát `1`; không sửa `data/`; `npm test` qua hết sau mỗi task; dừng cuối mỗi task để Nam đọc diff.

---

### Task 1: Tạo `src/dues.js` tính danh sách người chưa nộp đủ

**Files:**
- Create: `src/dues.js`
- Test: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]` trong `src/dues.js`.

- [ ] **Step 1: Viết unit test ban đầu trong `test/dues.test.js`**

Khẳng định `unpaidLines` với `2026-11`, `2026-10`, `2026-12` trên `loadEntries()`/`loadMembers()`, cùng fixture bộ nhớ cho tháng chỉ có khoản chi âm (`amount < 0`), tên khác dạng Unicode NFD/NFC qua `samePerson`, bỏ qua `active: false` và không chuyển tiền dư tháng trước.

- [ ] **Step 2: Chạy test mới để xác nhận thất bại**

Run: `node --test test/dues.test.js`
Expected: FAIL với lỗi `Cannot find module '../src/dues'` → mã thoát 1

- [ ] **Step 3: Tạo `src/dues.js` xuất `unpaidLines(entries, members, month)`**

Lấy `entriesOfMonth(entries, month)`, lọc khoản nộp `e.amount > 0`: nếu rỗng trả `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`. Ngược lại duyệt `members` (`m.active === true`, giữ thứ tự), cộng `e.amount` theo `samePerson(e.name, m.name)`; ai thiếu so với `MONTHLY_DUES` ghi `- ${m.name}: còn thiếu ${vnd(MONTHLY_DUES - paid)}`. Nếu không ai thiếu trả `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`; ngược lại ghép dòng đầu `Tháng ${monthLabel(month)}: ${unpaid.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` cùng các dòng thiếu.

- [ ] **Step 4: Chạy toàn bộ test và kiểm dữ liệu `data/`**

Run: `npm test`
Expected: toàn bộ 6 test cũ và `test/dues.test.js` qua hết (`fail 0`) → mã thoát 0

Run: `git status --short -- data/`
Expected: không có đầu ra (`data/ledger.json` và `data/members.json` giữ nguyên) → mã thoát 0

- [ ] **Step 5: Dừng để Nam đọc diff**

Chờ Nam kiểm tra `git diff` / `git status` cho Task 1 trước khi sang Task 2.

---

### Task 2: Nối nhánh lệnh `unpaid` hợp lệ vào `src/app.js`

**Files:**
- Modify: `src/app.js`
- Test: `test/app.test.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`), `unpaidLines(entries, members, month)` (`src/dues.js`).
- Produces: nhánh `command === 'unpaid'` trong `src/app.js` in các dòng từ `unpaidLines` ra stdout với mã thoát `0`.

- [ ] **Step 1: Viết test CLI trong `test/app.test.js` và nối nhánh `unpaid` trong `src/app.js`**

Trong `test/app.test.js` (dùng `spawnSync`), thêm test cho `unpaid 2026-11`, `unpaid 2026-10`, `unpaid 2026-12`. Trong `src/app.js`, khi `command === 'unpaid'` và `month = parseMonth(monthText)` hợp lệ, lặp từng dòng của `unpaidLines(loadEntries(), loadMembers(), month)` để `console.log(line)` và trả `0`.

- [ ] **Step 2: Kiểm chứng 3 trường hợp hợp lệ trên dữ liệu thật và bộ test**

Run: `node src/app.js unpaid 2026-11`
Expected: in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0

Run: `node src/app.js unpaid 2026-10`
Expected: in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0

Run: `node src/app.js unpaid 2026-12`
Expected: in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0

Run: `npm test`
Expected: toàn bộ test cũ và mới qua hết (`fail 0`) → mã thoát 0

- [ ] **Step 3: Dừng để Nam đọc diff**

Chờ Nam kiểm tra `git diff` cho Task 2 trước khi sang Task 3.

---

### Task 3: Xử lý lỗi đối số của `unpaid` trong `src/app.js` và kiểm tra phần cũ

**Files:**
- Modify: `src/app.js`
- Test: `test/app.test.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), nhánh `unpaid` và `total` trong `src/app.js`.
- Produces: báo lỗi `console.error` (mã thoát `1`) khi `unpaid` thiếu tháng hoặc tháng sai dạng, giữ nguyên lệnh `total` và cập nhật danh sách lệnh không hợp lệ thành `Các lệnh: total, unpaid`.

- [ ] **Step 1: Thêm test lỗi và hoàn thiện kiểm tra đối số trong `src/app.js`**

Thêm test vào `test/app.test.js` cho `unpaid` (thiếu tháng), `unpaid 2026-13`, `unpaid 11/2026` và `total 2026-11`. Trong `src/app.js`: thiếu `monthText === undefined` → `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả `1`; `parseMonth(monthText)` trả `null` → `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả `1`; cập nhật câu báo lệnh không có thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Kiểm chứng báo lỗi, phần cũ không đổi và sổ `data/`**

Run: `node src/app.js unpaid`
Expected: in lỗi ở stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1

Run: `node src/app.js unpaid 2026-13`
Expected: in lỗi ở stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1

Run: `node src/app.js total 2026-11`
Expected: in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0

Run: `npm test`
Expected: toàn bộ 6 test cũ và test mới qua hết (`fail 0`) → mã thoát 0

Run: `git status --short -- data/`
Expected: không có đầu ra (`data/ledger.json` và `data/members.json` giữ nguyên) → mã thoát 0

- [ ] **Step 3: Dừng để Nam đọc diff**

Chờ Nam kiểm tra `git diff` / `git status` kết thúc Task 3.

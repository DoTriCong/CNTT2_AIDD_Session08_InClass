# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` có hàm `unpaidLines(entries, members, month)` trả các dòng cần in. `src/app.js` chỉ đọc đối số, gọi hàm, in và đặt mã thoát. Dữ liệu chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn.
- Không sửa `data/`; không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tạo `src/dues.js` với hàm `unpaidLines` cơ bản

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết `unpaidLines`**

Lọc khoản của tháng, cộng theo người, so với `MONTHLY_DUES`; chỉ tính thành viên `active: true`; dùng `samePerson` để so tên; khoản chi (số âm) không tính; trả mảng dòng cần in.

- [ ] **Step 2: Kiểm**

Run: `node -e "const { unpaidLines } = require('./src/dues.js'); const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11')).join('\n'))"`
Expected: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ`

- [ ] **Step 3: Commit**

Run: `git add src/dues.js`
Run: `git commit -m "Thêm src/dues.js với unpaidLines cơ bản"`

### Task 2: Xử lý trường hợp mọi người đã nộp đủ

**Files:**
- Modify: `src/dues.js`

**Interfaces:**
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Sửa `unpaidLines`**

Khi mọi người active đã nộp đủ, trả mảng có một dòng `Tháng <MM/YYYY>: mọi người đã nộp đủ.`

- [ ] **Step 2: Kiểm**

Run: `node -e "const { unpaidLines } = require('./src/dues.js'); const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-10')).join('\n'))"`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.`

- [ ] **Step 3: Commit**

Run: `git add src/dues.js`
Run: `git commit -m "Xử lý trường hợp mọi người đã nộp đủ"`

### Task 3: Xử lý tháng chưa có khoản nộp nào

**Files:**
- Modify: `src/dues.js`

**Interfaces:**
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Sửa `unpaidLines`**

Khi tháng chưa có khoản nộp nào trong sổ, trả mảng có một dòng `Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.`

- [ ] **Step 2: Kiểm**

Run: `node -e "const { unpaidLines } = require('./src/dues.js'); const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-12')).join('\n'))"`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

- [ ] **Step 3: Commit**

Run: `git add src/dues.js`
Run: `git commit -m "Xử lý tháng chưa có khoản nộp nào"`

### Task 4: Nối lệnh `unpaid` vào `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` trong `src/dues.js`.
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>`.

- [ ] **Step 1: Sửa `src/app.js`**

Thêm case `unpaid`: đọc tháng bằng `parseMonth`, nếu null thì báo lỗi như lệnh `total`; gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng.

- [ ] **Step 2: Kiểm**

Run: `node src/app.js unpaid 2026-11`
Expected: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ`

- [ ] **Step 3: Commit**

Run: `git add src/app.js`
Run: `git commit -m "Nối lệnh unpaid vào app.js"`

### Task 5: Xử lý thiếu tham số tháng

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>`.

- [ ] **Step 1: Sửa `src/app.js`**

Khi lệnh `unpaid` thiếu tham số tháng, in `Cách dùng: node src/app.js unpaid <YYYY-MM>` và thoát mã 1.

- [ ] **Step 2: Kiểm**

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` (mã thoát 1)

- [ ] **Step 3: Commit**

Run: `git add src/app.js`
Run: `git commit -m "Xử lý thiếu tham số tháng cho lệnh unpaid"`

### Task 6: Xử lý tháng sai dạng

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>`.

- [ ] **Step 1: Sửa `src/app.js`**

Khi `parseMonth` trả null, in `Tháng không hợp lệ: <tháng> (cần dạng YYYY-MM, ví dụ 2026-11)` và thoát mã 1.

- [ ] **Step 2: Kiểm**

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` (mã thoát 1)

- [ ] **Step 3: Commit**

Run: `git add src/app.js`
Run: `git commit -m "Xử lý tháng sai dạng cho lệnh unpaid"`

### Task 7: Kiểm thử không ảnh hưởng phần cũ

**Files:**
- None

**Interfaces:**
- None

- [ ] **Step 1: Chạy test**

Run: `npm test`
Expected: (mã thoát 0)

- [ ] **Step 2: Kiểm lệnh total**

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` (mã thoát 0)

- [ ] **Step 3: Kiểm lệnh unpaid với tháng mọi người đủ**

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` (mã thoát 0)

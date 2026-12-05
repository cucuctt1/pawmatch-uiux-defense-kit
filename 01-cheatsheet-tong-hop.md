# 01 · Cheatsheet Tổng hợp Đồ án PawMatch (Tra cứu nhanh)

> Dùng để ôn trước giờ bảo vệ 10 phút hoặc mở tra nhanh khi giảng viên hỏi bất kỳ số liệu/quyết định nào trong báo cáo `Nhóm1.pdf` và file Figma `Projet UI/UX`.

---

## 1. Tóm tắt 30 giây (Elevator Pitch)
- **Vấn đề:** Thông tin nhận nuôi thú cưng phân tán, thiếu nhất quán; người nhận nuôi không rõ sức khỏe/lịch tiêm và trạng thái đơn sau khi gửi; người đăng bài dễ mất dữ liệu khi gián đoạn hoặc quay lại chỉnh sửa.
- **Giải pháp:** Ứng dụng di động **PawMatch** nối liền **3 Task Flow cốt lõi** trên 1 tài khoản duy nhất, hiển thị rõ trạng thái, bảo toàn dữ liệu khi gián đoạn và phục hồi lỗi nhất quán.
- **3 Con số vàng (v1 → v2):**
  - Tỷ lệ hoàn thành: **`66,7%` (10/15) → `100%` (15/15)** (`+33,3%`).
  - Thời gian trung bình / task: **`58,7s` → `45,7s`** (`−13,0s`, giảm `22,2%`; Task 3 giảm mạnh nhất `70s → 48s`, `−22s`).
  - Điểm dễ sử dụng SEQ (thang 1–7): **`4,1/7` → `5,8/7`** (`+1,7` điểm; vượt chuẩn ngành `5,5/7`).

---

## 2. Phương pháp Thiết kế: User-Centered Design (UCD)
- **Vì sao chọn UCD:** Phục vụ 2 nhóm người dùng khác mục tiêu & rủi ro (nhận nuôi vs đăng bài); liên kết chặt bằng chứng → Persona → Journey Map → Yêu cầu → 3 Task Flow → Prototype → 2 vòng kiểm thử.
- **Khác biệt Kế hoạch vs Thực tế:**
  - *Bối cảnh:* Không làm nghiên cứu thực địa dài ngày hay nhiều phiên đồng thiết kế (Contextual/Participatory chỉ dùng tham khảo) → thay bằng **khảo sát + phỏng vấn bán cấu trúc + khung PACT** để truy vết nhất quán trong thời lượng học phần.
  - *Kiểm thử:* Bổ sung đầy đủ **2 vòng** (Vòng 1 kiểm thử chéo Nhóm 2; Vòng 2 người dùng mục tiêu độc lập).

---

## 3. Nghiên cứu Người dùng (P1–P5, 3 Insights, 2 Personas, Journey Map, IA)

### 3.1. 5 Người phỏng vấn (Google Meet · 23–25/09/2026 · PV: Phong & Hải)
| Mã | Tuổi | Ngày PV | Nhóm | Bối cảnh & Nhu cầu cốt lõi |
| :---: | :---: | :---: | :--- | :--- |
| **P1** | 19 | 23/09/2026 | Nhận nuôi | Lần đầu cân nhắc → cần thông tin sức khỏe, lịch tiêm trước khi liên hệ |
| **P2** | 20 | 23/09/2026 | Nhận nuôi | Bị gián đoạn khi điền form → cần giữ dữ liệu & báo lỗi đúng vị trí |
| **P3** | 20 | 23/09/2026 | Nhận nuôi | Cùng gia đình cân nhắc → cần rõ trạng thái đơn & bước tiếp theo |
| **P4** | 21 | 25/09/2026 | Đăng bài | Đã đăng tìm chủ mới → cần hồ sơ đầy đủ & chọn ảnh bìa rõ |
| **P5** | 22 | 25/09/2026 | Đăng bài | Đã chia sẻ & quay lại sửa → cần xem trước & xác nhận đã cập nhật |

### 3.2. 3 Insight cốt lõi
1. **Thiếu thông tin sức khỏe & chăm sóc (P1):** *"Tôi đã lưu bài rồi mới nhận ra chưa biết lịch tiêm và thời gian cần chăm sóc."* → **Thẻ hồ sơ chăm sóc có cấu trúc**.
2. **Sợ mất dữ liệu & không rõ lỗi khi gián đoạn (P2):** *"Tôi đang điền thì phải quay lại làm việc; lúc trở lại không rõ thông tin còn hay mất."* → **Form 2 bước, lưu tiến độ, lỗi tại trường**.
3. **Mơ hồ trạng thái & kết quả thao tác (P3, P5):** *"Tôi thấy đã gửi nhưng không biết có cần chờ hay liên hệ ngay."* / *"Tôi mở lại bài công khai để xem ảnh và thông tin đã đổi chưa."* → **Timeline trạng thái & xác nhận cập nhật**.

### 3.3. 2 Persona
- **Persona chính — Khang (P-A · từ P1, P2, P3):** 22 tuổi, sinh viên, sống tại căn hộ. Cần lọc theo điều kiện sống, xem hồ sơ chăm sóc, nộp đơn không mất dữ liệu và theo dõi trạng thái.
- **Persona phụ — Châu (P-B · từ P4, P5):** 23 tuổi, đăng tin tìm mái ấm cho thú cưng. Cần quản lý tối đa 6 ảnh + chọn ảnh bìa, xem trước bài, lưu nháp và sửa bài không mất dữ liệu cũ.

### 3.4. User Journey Map (Khang) & 4 Cơ hội thiết kế
| Giai đoạn | Cảm xúc | Điểm đau | Cơ hội |
| :--- | :---: | :--- | :--- |
| 01 · Khám phá | Hứng thú (`85%`) | Tin phân tán, lọc chưa rõ | **YC02:** Bộ lọc theo loại thú cưng & khu vực |
| 02 · Đánh giá | **Phân vân (`40%`)** ↓ | Thiếu lịch tiêm & mức độ chăm sóc | **YC01:** Hồ sơ chăm sóc & sức khỏe có cấu trúc |
| 03 · Điền đơn | **Lo thiếu thông tin (`18%`)** ↓↓ | Sợ gián đoạn mất dữ liệu, không rõ lỗi | **YC04:** Form 2 bước, lưu tiến độ, báo lỗi tại trường |
| 04 · Xem lại & gửi | Yên tâm hơn (`70%`) | Sợ gửi nhầm thông tin cá nhân | **YC04:** Màn Review + nút Edit từng phần |
| 05 · Theo dõi | Chờ phản hồi (`52%`) | Không biết bước tiếp theo là gì | **YC03:** Timeline trạng thái & đặt lịch gặp (`14H`) |

### 3.5. Sitemap / Kiến trúc Thông tin (5 nhóm)
- **`1.0` Tài khoản** (Login, Sign up, Profile) · **`2.0` Khám phá** (`2.1`–`2.5`: Home, Swipe, Search/Filter, Pet Detail, Favorites) · **`3.0` Nhận nuôi** (`3.1`–`3.5`: Form 2 bước, Review, Success, My Applications, Detail/Chat/Meeting `14H`) · **`4.0` Bài đăng** (`4.1`–`4.4.2`: Share a Pet, Add Photos, Preview, My Posts, Edit/Delete) · **`5.0` Phản hồi** (Notifications, Status/Error/Empty states).

---

## 4. Lên Ý tưởng (Audit · HMW · Crazy 8 · Dot Voting)

- **Competitive Audit (3 đối thủ):**
  - *PetMatch Việt Nam (Trực tiếp):* Chuyên sâu nhận nuôi, nhưng thông tin sức khỏe chưa đồng đều.
  - *Passion Project (Trực tiếp):* Quy trình bài bản (form, PV, gặp shelter), nhưng phụ thuộc tổ chức & địa điểm cố định.
  - *Chợ Tốt / nhóm rao vặt (Gián tiếp):* Nhiều lựa chọn, dễ liên hệ, nhưng thiếu nhất quán, người dùng tự xác minh.
- **3 Câu HMW:** (1) Đánh giá nhanh thú cưng phù hợp điều kiện sống trước khi liên hệ; (2) Hoàn tất đơn từng bước, rà soát kỹ và biết rõ bước tiếp theo; (3) Tạo hồ sơ đáng tin, quản lý ảnh/nháp, xem trước và cập nhật bài sau công bố.
- **Crazy 8 → Dot Voting (quy ước ≥ 3 phiếu = trọng tâm):**
  - **11 phương án ĐƯỢC CHỌN (3–5 phiếu):** Tìm kiếm/bộ lọc/khu vực (5), Thẻ & hồ sơ chăm sóc (5), Đơn 2 bước (5), Timeline trạng thái (5), Feed trang chủ (4), Favorites (4), Lưu tiến độ & lỗi tại trường (4), Review trước gửi (4), Tạo hồ sơ cấu trúc (4), Thêm ảnh & ảnh bìa (4), Xem trước & xuất bản (4), Quản lý/sửa/xóa bài (3).
  - **3 phương án KHÔNG CHỌN trọng tâm (2 phiếu — giữ làm bổ trợ):** Nhãn xác minh nguồn, Màn hình gửi thành công riêng (`13`), Lưu nháp độc lập.

---

## 5. Hệ thống Thiết kế (Design System) & 3 Task Flows

- **Màu chủ đạo & WCAG 2.1:**
  - Primary Teal `#126E68` (Trắng/Teal = **`6,08:1` AA**) · Pressed `#0D5752` (`8,39:1` AAA) · Soft Mint `#D6F1EA` (Teal/Mint = **`5,10:1` AA**) · Warm Canvas `#FAF8F4` · Card `#FFFFFF` · Ink `#203A35` (Ink/Canvas = **`11,52:1` AAA**) · Secondary `#626A64` (`5,26:1` AA) · Border tương tác `#7D857E` (`3,80:1` WCAG 1.4.11).
  - Màu trạng thái (luôn kèm icon + chữ): Pending `#91460F`/`#FFF1DD`, Reviewing `#265FAF`/`#E3EFFD`, Approved `#126E68`/`#D6F1EA`, Error/Rejected `#B42332`/`#FCE7E8`.
- **Typography & Spacing:** `Manrope Bold 700` (Heading `32/24/18px`) + `Inter 400/500/600` (Body `16`, Label `14`, Caption `12px`) — giấy phép SIL OFL 1.1. Lưới **4pt base / ưu tiên 8pt** (`4, 8, 12, 16, 24, 32, 48px`). Vùng chạm tối thiểu **`48 × 48px`** (WCAG 2.5.8).
- **6 Components:** Button (3 kiểu × 4 trạng thái), Form Input (5 trạng thái), Favorite Control (2), Application Status Chip (4), Photo Upload Card (4), Bottom Navigation Item (3 — luôn có nhãn).
- **3 Task Flows & Căn cứ học thuật:**
  1. **Task 1 (`2.1→2.5`, Khang):** `05 Home` → `08 Pet Detail` — *Recognition > Recall, Gestalt (Proximity/Similarity), Visual Hierarchy, Fitts's Law, Visibility of Status*.
  2. **Task 2 (`2.4→3.5`, Khang):** `10–11 Form` → `12 Review Application` → `14H Meeting Request Sent` — *Error Prevention, User Control & Freedom, Transparency* (`"Submitting sends these answers to Alex Rivera"`).
  3. **Task 3 (`4.1→4.4.2`, Châu):** `16 Add Pet Photos` (`3 of 6 photos`, `Cover photo`, JPG/PNG ≤ 10 MB) → `17 Preview` → `18 Edit Post` (`Save Draft` / `Continue`) — *Visibility of Status, Direct Manipulation, Consistency & Standards (Jakob's Law), Recognition > Recall*.

---

## 6. Kiểm thử 2 Vòng, 5 Nhật ký lặp & 5 Backlog

### 6.1. Thiết lập & Kết quả định lượng
- **Vòng 1 (Buổi 9, 15–20p):** Kiểm thử chéo 5 thành viên **Nhóm 2** (Phùng Cẩm Tân, Dương Hoàng Sâm, Nguyễn Duy Thành Tài, Phạm Thiên Long, Tiêu Lâm Định Quốc).
- **Vòng 2 (05/10/2026, 20–25p):** 5 người dùng mục tiêu, think-aloud, không hướng dẫn, đo thêm SUS.

| Task | Hoàn thành v1 → v2 | Thời gian TB v1 → v2 | Giảm thời gian | SEQ (1–7) v1 → v2 |
| :--- | :---: | :---: | :---: | :---: |
| **T1 · Khám phá & lưu** | `4/5 (80%)` → **`5/5 (100%)`** | `51s` → **`45s`** | `−6s (−11,8%)` | `4,4` → **`6,1`** (`+1,7`) |
| **T2 · Gửi & theo dõi đơn** | `3/5 (60%)` → **`5/5 (100%)`** | `55s` → **`44s`** | `−11s (−20,0%)` | `3,8` → **`5,8`** (`+2,0`) |
| **T3 · Tạo & quản lý bài** | `3/5 (60%)` → **`5/5 (100%)`** | `70s` → **`48s`** | **`−22s (−31,4%)`** | `4,0` → **`5,5`** (`+1,5`) |
| **Tổng / Trung bình** | **`66,7%` → `100%`** | **`58,7s` → `45,7s`** | **`−13,0s (−22,2%)`** | **`4,1` → `5,8`** (`+1,7`) |

### 6.2. 5 Nhật ký lặp (Iterations) & Nielsen Heuristics
1. **#1 Đồng bộ cụm tìm kiếm `07–07C` (`H1, H4, H6`):** Giữ truy vấn & bộ lọc, hiển thị `Filters (3)`, đổi `Apply` → `Show 4 pets`, xóa từng điều kiện khi `07B No Results`.
2. **#2 Khép kín vòng đời Favorites (`H1, H3, H4`):** Đồng bộ icon/số lượng liên màn hình `08 → 09 → 09D`, bổ sung `09A Empty` có CTA quay lại khám phá.
3. **#3 Khép kín Lifecycle nhận nuôi (`H1, H2, H3, H7`):** Nối liền `Đơn → sửa lỗi → review → gửi → theo dõi → liên hệ → đặt lịch → 14H Meeting Request Sent`.
4. **#4 Thống nhất mô hình phục hồi lỗi (`H4, H5, H9`):** Lỗi dữ liệu tại đúng trường (`10B`, `18F`), lỗi hệ thống dùng banner cấp trang (`13A`, `16E`), giữ nguyên dữ liệu hợp lệ, CTA rõ (`Retry submission`, `Resolve upload to continue`).
5. **#5 Chuẩn hóa Content Lifecycle (`H1, H3, H5, H8`):** Chuỗi `Tạo → Nháp → Ảnh/Cover → Preview → Publishing → Published → Edit → Save/Discard → Delete` + hộp thoại `Discard Confirmation`.

### 6.3. 5 Vấn đề chưa xử lý (Backlog — Nielsen Severity 0–4)
1. Gợi ý cuộn ngang bộ lọc/danh sách (**Mức 1**) · 2. Nhánh thương lượng đổi lịch hẹn `14H` (**Mức 2**) · 3. Nút thay thế thao tác kéo-thả sắp xếp ảnh cho Accessibility (**Mức 2**) · 4. Mô phỏng độ trễ tải ảnh lớn trên Figma (**Mức 1**) · 5. Kiểm thử phiên liên tục nối liền 3 task flow (**Mức 2**).

### 6.4. Minh bạch sử dụng AI
- **Figma Agent** (Phong): chuẩn hóa UI/component/spacing · **ChatGPT/Codex** (Cả nhóm): rà soát heuristic, diễn đạt nhật ký lặp · **Gemini** (Hải, Khôi): rút gọn tiếng Việt & microcopy. **Không dùng ảnh AI trên slide; mọi quyết định cuối cùng do nhóm kiểm chứng trên Figma.**

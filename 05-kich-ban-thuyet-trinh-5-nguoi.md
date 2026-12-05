# 05 · Kịch bản Thuyết trình Đồ án PawMatch — 5 Thành viên (≤ 20 Phút)

> **Mục tiêu thời lượng:** **19 phút 00 giây** (dư 1 phút đệm dưới giới hạn 20 phút).  
> **Tốc độ nói chuẩn:** ~130–145 từ/phút. Mỗi thành viên nói **1 lượt liền mạch duy nhất** (3–4 phút/người).

---

## 1. Bảng Phân công & Căn giờ

| Thứ tự | Thành viên (MSSV) | Phần phụ trách | Slide | Thời lượng | Mốc đồng hồ |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **1** | **Lê Trung Phong** (`31241021765`) | Mở đầu, Tổng quan, Executive Summary & Phương pháp UCD | **01 – 05** | **3p 00s** | `00:00 → 03:00` |
| **2** | **Hồ Duy Hải** (`31241022939`) | Nghiên cứu người dùng (P1–P5, Insights, Persona, Journey Map, Problem & IA) | **06 – 12** | **3p 45s** | `03:00 → 06:45` |
| **3** | **Đỗ Sơn Thành** (`31241020790`) | Lên ý tưởng (Audit, HMW, Crazy 8, Dot Voting, Wireframe) & Hệ thống thiết kế | **13 – 21** | **4p 00s** | `06:45 → 10:45` |
| **4** | **Nguyễn Tuấn Khôi** (`31241020025`) | Giao diện 3 Task Flow cốt lõi, Accessibility & Đạo đức, 4 Prototype Demo | **22 – 28** | **4p 00s** | `10:45 → 14:45` |
| **5** | **Nguyễn Minh Thức** (`31241025109`) | Kiểm thử 2 vòng, Kết quả v1→v2, 5 Nhật ký lặp, Backlog, Minh bạch AI & Kết | **29 – 36** | **4p 15s** | `14:45 → 19:00` |

---

## 2. Lời thoại Chi tiết Từng Slide (01 → 36)

### PHẦN 1: MỞ ĐẦU & TỔNG QUAN (`00:00 – 03:00`) — Lê Trung Phong
- **Slide 01 `[0:25]`:** "Em xin kính chào thầy và các bạn. Hôm nay, Nhóm 1 xin trình bày đồ án môn Thiết kế Giao diện với sản phẩm **PawMatch** — ứng dụng hỗ trợ tìm kiếm thú cưng phù hợp, gửi và theo dõi đơn nhận nuôi minh bạch, đồng thời giúp người chia sẻ đăng và quản lý bài tìm mái ấm mới một cách an tâm."
- **Slide 02 `[0:30]`:** "Nhóm em gồm 5 thành viên: em là **Lê Trung Phong** phụ trách điều phối và đồng bộ Prototype tổng; bạn **Hồ Duy Hải** phụ trách nghiên cứu người dùng và Task Flow 1; bạn **Nguyễn Tuấn Khôi** phụ trách Journey Map, Problem Statement và Task Flow 2; bạn **Đỗ Sơn Thành** phụ trách Ideation và Task Flow 3; và bạn **Nguyễn Minh Thức** phụ trách tổng hợp kiểm thử khả dụng, rà soát Heuristic và Accessibility."
- **Slide 03 `[0:25]`:** "Bài trình bày gồm **6 phần** theo đúng mạch UCD: tổng quan và phương pháp, nghiên cứu người dùng, lên ý tưởng, hệ thống thiết kế, giao diện 3 Task Flow cốt lõi, và bằng chứng kiểm thử lặp lại qua 2 vòng."
- **Slide 04 `[0:55]`:** *[Chỉ 3 KPI]* "Ba con số nổi bật sau 2 vòng kiểm thử: tỷ lệ hoàn thành tăng từ **66,7% lên 100%** (15/15 lượt ở vòng 2); thời gian trung bình giảm **13 giây**, từ **58,7s xuống 45,7s** (Task 3 giảm mạnh nhất `70s → 48s`); điểm dễ sử dụng **SEQ** tăng từ **4,1 lên 5,8/7**. Kết quả này đến từ việc giải quyết 3 điểm đứt gãy thực tế: thông tin nhận nuôi phân tán, không rõ trạng thái đơn sau khi gửi, và dễ mất dữ liệu khi gián đoạn — thông qua 3 Task Flow cốt lõi."
- **Slide 05 `[0:45]`:** "Nhóm chọn **User-Centered Design (UCD)** vì phục vụ 2 nhóm người dùng khác mục tiêu và rủi ro, giúp nối chặt bằng chứng phỏng vấn sang Persona, Task Flow và kiểm thử. So với kế hoạch ban đầu, nhóm thay nghiên cứu thực địa dài ngày bằng khảo sát, phỏng vấn bán cấu trúc và khung PACT, đồng thời bổ sung vòng kiểm thử thứ 2 với người dùng mục tiêu. *[Chuyền micro]* Mời bạn **Duy Hải** trình bày Phần 2."

### PHẦN 2: NGHIÊN CỨU NGƯỜI DÙNG (`03:00 – 06:45`) — Hồ Duy Hải
- **Slide 06 `[0:10]`:** "Cảm ơn Phong. Trong Phần 2, em sẽ trình bày cách nhóm tìm hiểu người dùng và các điểm vấp thực tế."
- **Slide 07 `[0:45]`:** "Nhóm phỏng vấn bán cấu trúc qua Google Meet (23–25/09/2026) với **5 người tham gia** 19–22 tuổi, mã hóa ẩn danh **P1–P5**: P1–P3 thuộc nhóm tìm nhận nuôi, còn P4–P5 thuộc nhóm đã đăng và quay lại sửa bài tìm chủ mới."
- **Slide 08 `[0:50]`:** "Ba insight lặp lại rõ rệt: (1) từ P1 — cần thông tin sức khỏe, lịch tiêm và thời gian chăm sóc trước khi liên hệ → thẻ hồ sơ chăm sóc có cấu trúc; (2) từ P2 — sợ mất dữ liệu và không rõ vị trí lỗi khi bị gián đoạn → form 2 bước, lưu tiến độ, lỗi tại trường; (3) từ P3 & P5 — mơ hồ trạng thái sau khi gửi đơn hoặc sửa bài → timeline trạng thái và xác nhận cập nhật."
- **Slide 09 `[0:35]`:** "Persona chính **Khang (P-A)** tổng hợp từ P1–P3: 22 tuổi, sinh viên sống căn hộ, cần lọc theo điều kiện sống và biết rõ bước tiếp theo sau khi gửi đơn."
- **Slide 10 `[0:30]`:** "Persona phụ **Châu (P-B)** tổng hợp từ P4–P5: 23 tuổi, người đăng bài tìm mái ấm, cần quản lý nhiều ảnh bìa rõ ràng, xem trước và giữ lại phần đã viết khi gián đoạn."
- **Slide 11 `[0:45]`:** *[Chỉ cột 02 & 03 màu đỏ]* "Trên **User Journey Map** của Khang qua 5 giai đoạn, cảm xúc chạm đáy ở **Đánh giá (40%)** và **Điền đơn (18%)**, từ đó sinh ra trực tiếp **4 cơ hội YC01–YC04**."
- **Slide 12 `[0:30]`:** "Từ **Problem Statement 5W1H**, nhóm tổ chức Sitemap thành **5 nhóm `1.0–5.0`** (Tài khoản, Khám phá, Nhận nuôi, Bài đăng, Phản hồi) trên cùng một tài khoản. *[Chuyền micro]* Mời bạn **Sơn Thành** trình bày Phần 3 và Phần 4."

### PHẦN 3 & 4: LÊN Ý TƯỞNG & HỆ THỐNG THIẾT KẾ (`06:45 – 10:45`) — Đỗ Sơn Thành
- **Slide 13 `[0:10]`:** "Cảm ơn Hải. Ở Phần 3, nhóm chuyển từ vấn đề sang giải pháp qua phân tích đối thủ, HMW, phân kỳ–hội tụ và wireframe."
- **Slide 14 `[0:40]`:** "Qua **Competitive Audit** 3 đối thủ (*PetMatch Việt Nam*, *Passion Project*, *Chợ Tốt/nhóm rao vặt*), không bên nào làm trọn một hành trình xuyên suốt. PawMatch lấp khoảng trống bằng luồng 3 trong 1: lọc theo điều kiện sống → đơn 2 bước & timeline → quản lý bài không mất dữ liệu."
- **Slide 15 `[0:35]`:** "Ba cơ hội lớn được chuyển thành **3 câu HMW** gắn trực tiếp 3 Task Flow: Khám phá & đánh giá, Nộp & theo dõi đơn, Tạo & quản lý bài."
- **Slide 16 `[0:30]`:** "Cả **5 thành viên** phác thảo độc lập **Crazy 8**, rồi gom thành **15 nhóm chức năng** để **Dot Voting**; theo quy ước **≥ 3 phiếu = trọng tâm**, nhóm chốt **11 phương án cốt lõi**."
- **Slide 17 `[0:35]`:** "Nhóm dựng 3 bộ **Wireframe low-fi trên Draw.io** để kiểm chứng luồng trước khi lên high-fi. Các chức năng 3–5 phiếu vào trọng tâm; các mục 2 phiếu (nhãn xác minh, màn thành công riêng, lưu nháp độc lập) giữ làm bổ trợ."
- **Slide 18 `[0:10]`:** "Chuyển sang Phần 4: **Hệ thống thiết kế PawMatch** — *'A caring palette. Clear by design.'*"
- **Slide 19 `[0:40]`:** *[Chỉ bảng WCAG & 60–30–10]* "Bảng màu theo quy tắc **60–30–10**: 60% nền kem `#FAF8F4`, 30% thẻ trắng `#FFFFFF`, 10% nhấn **Primary Teal `#126E68`**. Đã kiểm chứng WCAG 2.1: Trắng/Teal **6,08:1 (AA)**, Teal/Mint **5,10:1 (AA)**, Ink/Canvas **11,52:1 (AAA)**; 4 màu trạng thái luôn đi kèm chữ + icon."
- **Slide 20 `[0:35]`:** "Typography dùng **Manrope Bold** (tiêu đề) + **Inter** (nội dung) chuẩn SIL OFL 1.1, 6 bậc `12–32px`; lưới **4pt base / ưu tiên 8pt**; vùng chạm tối thiểu **`48×48px`** (WCAG 2.5.8)."
- **Slide 21 `[0:25]`:** "Thư viện **6 nhóm component** dùng Variants & Auto Layout trên Figma làm một nguồn sự thật cho cả 3 prototype. *[Chuyền micro]* Mời bạn **Tuấn Khôi** trình bày Phần 5."

### PHẦN 5: GIAO DIỆN, 3 TASK FLOW & ACCESSIBILITY (`10:45 – 14:45`) — Nguyễn Tuấn Khôi
- **Slide 22 `[0:15]`:** "Cảm ơn Thành. Em sẽ trình bày 3 Task Flow cốt lõi gắn trực tiếp với căn cứ học thuật."
- **Slide 23 `[0:55]`:** "**Task Flow 1 (`05 Home → 08 Pet Detail`)**: Home đặt tìm kiếm và 4 chip lọc ngay vùng nhìn đầu (*Recognition > Recall*). Pet Detail ưu tiên ảnh lớn, nhãn *Available for adoption*, 4 thông số gom hàng quét nhanh (*Gestalt*), và 2 nút *Save to Favorites* / *Apply to Adopt* cố định ở đáy dễ chạm bằng ngón cái (*Fitts's Law*)."
- **Slide 24 `[0:45]`:** "**Task Flow 2 (`12 Review Application`)**: Tóm tắt đơn kèm nút **Edit** từng phần (*Error Prevention*, *User Control*) và ghi minh bạch *'Submitting sends these answers to Alex Rivera'* (*Transparency*)."
- **Slide 25 `[0:40]`:** "**Task Flow 3A (`16 Add Pet Photos`)**: Hiển thị **`3 of 6 photos`** (*Visibility of Status*), nhãn **`Cover photo`**, báo trước giới hạn **JPG/PNG ≤ 10 MB** (*Error Prevention*) và hỗ trợ kéo sắp xếp (*Direct Manipulation*)."
- **Slide 26 `[0:40]`:** "**Task Flow 3B (`18 Edit Post`)**: Điền sẵn toàn bộ dữ liệu và giữ nguyên ảnh cũ (*Recognition > Recall*), tái sử dụng cấu trúc luồng tạo bài (*Jakob's Law*), có rõ 2 nút `Save Draft` và `Continue`."
- **Slide 27 `[0:45]`:** "**Accessibility & Đạo đức thiết kế**: Đảm bảo 3 trụ cột — tương phản WCAG 1.4.3/1.4.11 (`#626A64` chữ phụ, `#7D857E` viền tương tác); không chỉ dựa vào màu (WCAG 1.4.1/2.5.8, vùng chạm 48px); và Privacy by Design — có hộp thoại *Discard changes?*, không dùng đồng hồ đếm ngược hay dark pattern thúc ép nhận nuôi."
- **Slide 28 `[0:20]`:** "Toàn bộ đóng gói thành **4 Prototype tương tác** trên Figma (1 bản tổng + 3 bản lẻ) sẵn sàng demo. *[Chuyền micro]* Mời bạn **Minh Thức** trình bày Phần 6."

### PHẦN 6: KIỂM THỬ, LẶP LẠI & TỰ ĐÁNH GIÁ (`14:45 – 19:00`) — Nguyễn Minh Thức
- **Slide 29 `[0:10]`:** "Cảm ơn Khôi. Em xin trình bày bằng chứng kiểm thử theo chu trình **đo — sửa — đo lại**."
- **Slide 30 `[0:40]`:** "Nhóm chạy **2 vòng kiểm thử** cùng 3 kịch bản: Vòng 1 kiểm thử chéo với **5 bạn Nhóm 2** (buổi 9); Vòng 2 với **5 người dùng mục tiêu** ẩn danh ngày 05/10/2026 theo phương pháp **think-aloud**, không hướng dẫn, đo thêm thang điểm SUS."
- **Slide 31 `[0:50]`:** *[Chỉ 3 biểu đồ]* "Prototype v2 cải thiện ở cả 3 chỉ số trên cả 3 task: hoàn thành đạt **100%** (T1 `80→100%`, T2 & T3 `60→100%`); thời gian giảm đều (T1 `51→45s`, T2 `55→44s`, **T3 giảm mạnh nhất 22s từ `70→48s`**); điểm SEQ tăng lên **`5,5 – 6,1 / 7`**."
- **Slide 32 `[0:45]`:** "**Nhật ký lặp #1–#2**: Đồng bộ cụm `07–07C` (`H1, H4, H6`) — giữ truy vấn, hiện `Filters (3)`, đổi `Apply` → **`Show 4 pets`**, xóa từng điều kiện khi không có kết quả; và khép kín vòng đời Favorites (`H1, H3, H4`) kèm empty state."
- **Slide 33 `[0:45]`:** "**Nhật ký lặp #3–#4**: Khép kín lifecycle nhận nuôi đến màn **`14H Meeting Request Sent`** (`H1, H2, H3, H7`); và thống nhất mô hình phục hồi lỗi (`H4, H5, H9`) — lỗi tại trường + banner cấp trang, giữ nguyên dữ liệu, CTA `Retry submission`."
- **Slide 34 `[0:30]`:** "**Nhật ký lặp #5**: Chuẩn hóa vòng đời bài đăng (`H1, H3, H5, H8`) với `Publishing · please wait`, `Fix errors to continue` và hộp thoại **Discard Confirmation** chống mất dữ liệu."
- **Slide 35 `[0:40]`:** "Nhóm ghi nhận trung thực **5 vấn đề tồn đọng** mức nhẹ (Severity 1–2): gợi ý cuộn ngang, thương lượng đổi lịch hẹn, nút thay thế kéo-thả ảnh, mô phỏng độ trễ tải ảnh và test phiên nối liền 3 flow. Bài học lớn nhất: mọi thay đổi đều cần bằng chứng dữ liệu, và nếu làm lại sẽ chạy test ngắn & kiểm tra accessibility sớm hơn."
- **Slide 36 `[0:25]`:** "Nhóm khai báo minh bạch việc dùng AI ở vai trò hỗ trợ (Figma Agent, ChatGPT/Codex, Gemini; slide không dùng ảnh AI; mọi quyết định do nhóm tự kiểm chứng). Phần trình bày của Nhóm 1 đến đây là hết. Cảm ơn thầy và các bạn, nhóm sẵn sàng nhận câu hỏi ạ!"

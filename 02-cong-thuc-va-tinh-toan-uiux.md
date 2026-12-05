# 02 · Toàn bộ Công thức & Tính toán UI/UX Áp dụng trong PawMatch

> Tài liệu này tổng hợp **12 công thức & định luật cốt lõi** của học phần Thiết kế Giao diện (UI/UX), kèm **cách thay số thực tế** đã được kiểm chứng bằng Python trên bảng màu Figma `Projet UI/UX` và số liệu kiểm thử trong báo cáo `Nhóm1.pdf`.

---

## 1. Công thức Tương phản Màu WCAG 2.1 (Contrast Ratio & Relative Luminance)

### Công thức chuẩn W3C WCAG 2.1
1. **Chuẩn hóa từng kênh màu sRGB** ($R_{8bit}, G_{8bit}, B_{8bit} \in [0, 255]$):
   $$C_{sRGB} = \frac{C_{8bit}}{255}$$
   $$C_{lin} = \begin{cases} \dfrac{C_{sRGB}}{12.92}, & \text{nếu } C_{sRGB} \le 0.03928 \\[8pt] \left(\dfrac{C_{sRGB} + 0.055}{1.055}\right)^{2.4}, & \text{nếu } C_{sRGB} > 0.03928 \end{cases}$$

2. **Độ chói tương đối (Relative Luminance $L \in [0, 1]$):**
   $$L = 0.2126 \cdot R_{lin} + 0.7152 \cdot G_{lin} + 0.0722 \cdot B_{lin}$$

3. **Tỷ lệ tương phản (Contrast Ratio $CR \in [1, 21]$):**
   $$CR = \frac{L_1 + 0.05}{L_2 + 0.05} \quad (\text{với } L_1 \ge L_2)$$

### Ngưỡng đạt chuẩn WCAG 2.1
- **Chữ thường (`< 18pt` hoặc `< 14pt bold`):** `≥ 4.5:1` (**AA** — WCAG 1.4.3) · `≥ 7.0:1` (**AAA** — WCAG 1.4.6).
- **Chữ lớn (`≥ 18pt` hoặc `≥ 14pt bold`):** `≥ 3.0:1` (**AA**) · `≥ 4.5:1` (**AAA**).
- **Thành phần giao diện & viền tương tác (Non-text UI):** `≥ 3.0:1` (**AA** — WCAG 1.4.11).

### Ví dụ giải tay mẫu (Cặp nút chính Trắng `#FFFFFF` trên Primary Teal `#126E68`)
- Với `#FFFFFF`: $R=G=B=1 \implies L_1 = 1.0000$.
- Với `#126E68` ($R=18, G=110, B=104$):
  - $R_{sRGB} = 18/255 = 0.0706 \implies R_{lin} = ((0.0706+0.055)/1.055)^{2.4} = 0.0060$
  - $G_{sRGB} = 110/255 = 0.4314 \implies G_{lin} = ((0.4314+0.055)/1.055)^{2.4} = 0.1559$
  - $B_{sRGB} = 104/255 = 0.4078 \implies B_{lin} = ((0.4078+0.055)/1.055)^{2.4} = 0.1384$
  - $L_2 = 0.2126(0.0060) + 0.7152(0.1559) + 0.0722(0.1384) = 0.1228$
- Suy ra:
  $$CR = \frac{1.0000 + 0.05}{0.1228 + 0.05} = \frac{1.05}{0.1728} \approx \mathbf{6.08:1} \quad (\text{Đạt WCAG AA})$$

### Bảng Kiểm chứng 12 Cặp màu Thực tế của PawMatch (Đã xác minh bằng Python)

| Cặp màu | Chữ / Viền (FG) | $L_{FG}$ | Nền (BG) | $L_{BG}$ | Tỷ lệ $CR$ | Mức WCAG 2.1 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Chữ trắng / Nút Primary Teal** | `#FFFFFF` | `1.0000` | `#126E68` | `0.1228` | **`6.08:1`** | **AA** (1.4.3) |
| **Chữ trắng / Nút Pressed Teal** | `#FFFFFF` | `1.0000` | `#0D5752` | `0.0751` | **`8.39:1`** | **AAA** |
| **Teal / Nền nhấn Soft Mint** | `#126E68` | `0.1228` | `#D6F1EA` | `0.8315` | **`5.10:1`** | **AA** (1.4.3) |
| **Ink (Chữ chính) / Warm Canvas** | `#203A35` | `0.0359` | `#FAF8F4` | `0.9399` | **`11.52:1`** | **AAA** (1.4.6) |
| **Ink (Chữ chính) / White Card** | `#203A35` | `0.0359` | `#FFFFFF` | `1.0000` | **`12.22:1`** | **AAA** |
| **Secondary / Warm Canvas** | `#626A64` | `0.1382` | `#FAF8F4` | `0.9399` | **`5.26:1`** | **AA** (1.4.3) |
| **Secondary / White Card** | `#626A64` | `0.1382` | `#FFFFFF` | `1.0000` | **`5.58:1`** | **AA** (1.4.3) |
| **Viền tương tác / White Card** | `#7D857E` | `0.2264` | `#FFFFFF` | `1.0000` | **`3.80:1`** | **AA Non-text** (1.4.11) |
| **Status: Pending** | `#91460F` | `0.1043` | `#FFF1DD` | `0.8939` | **`6.12:1`** | **AA** |
| **Status: Reviewing** | `#265FAF` | `0.1169` | `#E3EFFD` | `0.8516` | **`5.40:1`** | **AA** |
| **Status: Approved** | `#126E68` | `0.1228` | `#D6F1EA` | `0.8315` | **`5.10:1`** | **AA** |
| **Status: Error / Rejected** | `#B42332` | `0.1114` | `#FCE7E8` | `0.8367` | **`5.50:1`** | **AA** |

---

## 2. Quy tắc Phối màu 60 – 30 – 10
- **Công thức phân bổ diện tích thị giác:**
  $$\text{Dominant (Nền)} : \text{Secondary (Bề mặt)} : \text{Accent (Điểm nhấn)} = 60\% : 30\% : 10\%$$
- **Áp dụng trong PawMatch:**
  - **60% Warm Canvas (`#FAF8F4`):** Nền tổng thể ấm áp, giảm chói so với trắng tinh `#FFFFFF`.
  - **30% Card & Neutral (`#FFFFFF`, `#DEDCD3`, `#F0EBE3`):** Thẻ nội dung, khối nhập liệu, vùng tách thông tin.
  - **10% Primary Teal (`#126E68`):** Chỉ dành cho CTA chính (`Apply to Adopt`, `Continue`), link, tab active và điểm nhấn hành động → người dùng nhìn là biết ngay nút nào quan trọng nhất.

---

## 3. Hệ lưới 4pt / 8pt, Thang chữ (Type Scale) & Vùng chạm WCAG 2.5.8

### Lưới không gian (Spatial Grid)
$$s_k = 4 \cdot k \quad (\text{ưu tiên } 8 \cdot m \text{ cho khối lớn})$$
- **Chi tiết nhỏ:** `4px` (icon–label), `8px` (chip/badge), `12px` (nhóm nhỏ).
- **Khối & bố cục:** `16px` (padding thẻ), `24px` (giữa trường form), `32px` (giữa khối), `48px` (tách section / lề lớn trên slide là `96px = 12 × 8`).

### Tỷ lệ Dòng chữ (Line-Height Ratio)
$$\text{Line-Height Ratio} = \frac{\text{Line Height (px)}}{\text{Font Size (px)}}$$

| Bậc chữ (Figma Style) | Font | Size | Line Height | Tỷ lệ $LH / FS$ | Vai trò |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `PawMatch/Heading/Display` | Manrope Bold 700 | `32px` | `40px` | **`1.25`** | Tiêu đề lớn |
| `PawMatch/Heading/Title` | Manrope Bold 700 | `24px` | `32px` | **`1.33`** | Tiêu đề màn hình |
| `PawMatch/Heading/Section` | Manrope Bold 700 | `18px` | `26px` | **`1.44`** | Tiêu đề mục |
| `PawMatch/Body/Regular` | Inter Regular 400 | `16px` | `24px` | **`1.50`** | Nội dung chính (chuẩn đọc dễ `1.5`) |
| `PawMatch/Label/Action` | Inter SemiBold 600 | `14px` | `20px` | **`1.43`** | Nhãn nút, chip |
| `PawMatch/Caption/Metadata` | Inter Medium 500 | `12px` | `18px` | **`1.50`** | Metadata, timestamp |

### Vùng chạm tối thiểu (Touch Target — WCAG 2.5.8 & Material/Apple HIG)
- Kích thước tối thiểu: **$W \ge 48\text{px}, \; H \ge 48\text{px}$** (vượt xa mức tối thiểu `24×24px` của WCAG 2.5.8 AA và đạt chuẩn `48×48dp` của Material Design / `44×44pt` của Apple HIG).
- Khoảng cách giữa 2 vùng chạm liền kề: **$\ge 8\text{px}$** để tránh bấm nhầm (*fat-finger error*).

---

## 4. Định luật Fitts (Fitts's Law)

### Công thức
- **Dạng gốc (Fitts, 1954):**
  $$MT = a + b \cdot \log_2\left(\frac{2D}{W}\right)$$
- **Dạng Shannon (MacKenzie, 1992 — phổ biến trong HCI):**
  $$MT = a + b \cdot \log_2\left(\frac{D}{W} + 1\right)$$
  Trong đó: $MT$ = thời gian di chuyển tới mục tiêu, $D$ = khoảng cách từ điểm bắt đầu (ngón cái) đến tâm mục tiêu, $W$ = kích thước mục tiêu dọc theo hướng di chuyển, $ID = \log_2(D/W + 1)$ = chỉ số độ khó (*Index of Difficulty*, đơn vị `bits`).

### Áp dụng trong PawMatch
- **Cố định 2 nút CTA (`Save to Favorites`, `Apply to Adopt`) ở đáy màn hình `08 Pet Detail`** và **Bottom Navigation Bar** ở đáy màn hình → giảm tối đa khoảng cách $D$ trong vùng với tự nhiên của ngón cái (*Thumb Zone*).
- **Nút CTA chính rộng toàn chiều ngang (full-width) và cao $\ge 48\text{px}$** → tăng $W$, làm giảm $ID$ và rút ngắn $MT$.

---

## 5. Định luật Hick–Hyman (Hick's Law)

### Công thức
$$RT = a + b \cdot \log_2(n + 1)$$
Trong đó: $RT$ = thời gian phản ứng / ra quyết định (*Reaction Time*), $n$ = số lượng lựa chọn đồng thời ngang hàng, $a, b$ = hằng số thực nghiệm.

### Áp dụng trong PawMatch
- **Trang chủ `05 Home`:** Chỉ hiển thị **4 chip lọc nhanh** (*Dogs, Cats, Small Pets, Near Me*) ở vùng nhìn đầu tiên thay vì đổ toàn bộ 15+ bộ lọc ra màn hình → giảm $n$ và giảm $RT$.
- **Thanh điều hướng dưới (Bottom Nav) & Sitemap:** Giới hạn **5 nhóm chức năng** (`1.0–5.0`), giữ $\log_2(5+1) \approx 2.58\text{ bits}$.
- **Đơn nhận nuôi (`10–11 Adoption`):** Chia biểu mẫu dài thành **2 bước** + 1 màn **Review (`12`)** thay vì dồn 15 trường vào 1 trang (kết hợp **Progressive Disclosure** & **Miller's Law**).

---

## 6. Định luật Miller (Miller's Law), Jakob's Law & Nguyên tắc Gestalt

- **Miller's Law ($7 \pm 2$, hiện đại là $4 \pm 1$ chunk):** Gom thông tin thú cưng trên `08 Pet Detail` thành từng cụm nhỏ (1 hàng 4 thông số: Tuổi · Giới tính · Kích thước · Vị trí) thay vì đoạn văn dài.
- **Jakob's Law:** Màn hình `18 Edit Post` tái sử dụng **100% cấu trúc của luồng tạo bài** (`15–17`) và Bottom Nav nằm ở đáy màn hình theo chuẩn ứng dụng di động quen thuộc → người dùng không cần học lại.
- **Gestalt Principles:**
  - *Proximity (Gần nhau):* Nhãn lỗi đặt sát ngay dưới ô input bị lỗi (`10B`, `18F`).
  - *Similarity (Tương đồng):* Mọi Status Chip dùng chung cấu trúc pill + icon + chữ; mọi CTA chính dùng chung màu `#126E68`.
  - *Common Region (Vùng chung):* Thẻ trắng `#FFFFFF` có viền `#DEDCD3` gom trọn thông tin của từng thú cưng hoặc từng bước đơn.
  - *Figure–Ground (Hình–Nền):* Tách rõ thẻ trắng (`#FFFFFF`) nổi trên nền kem (`#FAF8F4`) với Elevation `E1 Raised` (`0 2px 8px rgba(32,58,53,0.08)`).

---

## 7. Công thức Đo lường Usability Testing trong `Nhóm1.pdf`

### 7.1. Tỷ lệ Hoàn thành Tác vụ (Task Completion Rate — TCR)
$$\text{TCR} = \frac{\text{Số lượt hoàn thành thành công}}{\text{Tổng số lượt thực hiện}} \times 100\%$$
- **Vòng 1 (v1):** T1 = $4/5 = 80\%$, T2 = $3/5 = 60\%$, T3 = $3/5 = 60\%$ → Tổng: $\dfrac{4+3+3}{15} = \dfrac{10}{15} = \mathbf{66.7\%}$.
- **Vòng 2 (v2):** T1 = $5/5 = 100\%$, T2 = $5/5 = 100\%$, T3 = $5/5 = 100\%$ → Tổng: $\dfrac{15}{15} = \mathbf{100\%}$ (**+33,3 điểm %**).

### 7.2. Thời gian Hoàn thành Trung bình (Time on Task) & Mức Cải thiện ($\Delta\%$)
$$\bar{t} = \frac{1}{N} \sum_{i=1}^{N} t_i \qquad ; \qquad \Delta\% = \frac{\bar{t}_{v2} - \bar{t}_{v1}}{\bar{t}_{v1}} \times 100\%$$
- **Task 1:** $51\text{s} \to 45\text{s}$ ($\Delta = -6\text{s}$, **$-11.8\%$**)
- **Task 2:** $55\text{s} \to 44\text{s}$ ($\Delta = -11\text{s}$, **$-20.0\%$**)
- **Task 3:** $70\text{s} \to 48\text{s}$ ($\Delta = -22\text{s}$, **$-31.4\%$** — cải thiện mạnh nhất!)
- **Trung bình 3 task:** $\bar{t}_{v1} = \dfrac{51+55+70}{3} = \mathbf{58.7\text{s}} \to \bar{t}_{v2} = \dfrac{45+44+48}{3} = \mathbf{45.7\text{s}}$ ($\Delta = -13.0\text{s}$, **$-22.2\%$**).

### 7.3. Điểm Dễ sử dụng SEQ (Single Ease Question — Thang 1 đến 7)
$$\overline{\text{SEQ}} = \frac{1}{N} \sum_{i=1}^{N} s_i \quad (1 = \text{Rất khó}, \; 7 = \text{Rất dễ})$$
- **Benchmark ngành (MeasuringU / Sauro):** Trung bình ngành khoảng **`5.3 – 5.5 / 7`**.
- **Kết quả PawMatch:**
  - T1: `4.4 → 6.1` (`+1.7`, `+38.6%`)
  - T2: `3.8 → 5.8` (`+2.0`, `+52.6%`)
  - T3: `4.0 → 5.5` (`+1.5`, `+37.5%`)
  - **Trung bình:** $\dfrac{4.4+3.8+4.0}{3} = \mathbf{4.07 \approx 4.1} \to \dfrac{6.1+5.8+5.5}{3} = \mathbf{5.80}$ (vượt benchmark ngành!).

### 7.4. Thang điểm SUS (System Usability Scale — Thang 0 đến 100, Brooke 1996)
Dùng ở cuối phiên kiểm thử Vòng 2 (gồm 10 câu Likert 1–5: 5 câu lẻ tích cực, 5 câu chẵn tiêu cực):
$$\text{SUS} = 2.5 \times \left[ \sum_{i \in \{1,3,5,7,9\}} (x_i - 1) + \sum_{j \in \{2,4,6,8,10\}} (5 - x_j) \right]$$
- **Diễn giải thang điểm SUS (Bangor et al.):**
  - `< 50`: Kém (*Poor*) · `50 – 67`: Cần cải thiện (*Marginal*) · **`68`**: Trung bình ngành (*Average*) · `70 – 80`: Tốt (*Good*) · `> 80.3`: Xuất sắc (*Excellent*).

---

## 8. Quy tắc 5 Người dùng của Nielsen (Nielsen's 5-User Rule)

### Công thức đường cong phát hiện lỗi khả dụng (Nielsen & Landauer, 1993)
$$P(n) = 1 - (1 - L)^n$$
Trong đó:
- $P(n)$: tỷ lệ lỗi khả dụng được phát hiện khi kiểm thử với $n$ người.
- $L$: xác suất một người dùng phát hiện ra một lỗi (giá trị thực nghiệm trung bình $L \approx 0.31$).

### Thay số với $n = 5$ (số người test mỗi vòng của PawMatch)
$$P(5) = 1 - (1 - 0.31)^5 = 1 - (0.69)^5 = 1 - 0.1564 \approx \mathbf{0.8436 \approx 84.4\% \approx 85\%}$$
> **Ý nghĩa khi trả lời giảng viên:** Test 5 người/vòng đã đủ phát hiện ~85% lỗi khả dụng trọng yếu; thay vì dồn 10 người test 1 bản v1, chia thành **2 vòng × 5 người** (đo → sửa → đo lại) mang lại hiệu quả cải thiện sản phẩm cao hơn nhiều!

---

## 9. Thang Đánh giá Mức độ Nghiêm trọng Lỗi (Nielsen Severity Rating 0–4)

Đánh giá dựa trên **3 yếu tố**: **Frequency** (Tần suất gặp) · **Impact** (Mức ảnh hưởng khi gặp) · **Persistence** (Mức độ lặp lại/khó vượt qua).

| Mức | Ý nghĩa | Trạng thái trong PawMatch (Backlog 7.4) |
| :---: | :--- | :--- |
| **0** | Không phải lỗi khả dụng | — |
| **1** | Lỗi thẩm mỹ (*Cosmetic*) — sửa khi dư thời gian | Gợi ý cuộn ngang (`#1`), mô phỏng độ trễ tải ảnh (`#4`) |
| **2** | Lỗi nhỏ (*Minor*) — ưu tiên sửa thấp | Thương lượng đổi lịch `14H` (`#2`), nút thay thế kéo-thả ảnh (`#3`), test phiên nối liền 3 flow (`#5`) |
| **3** | Lỗi lớn (*Major*) — bắt buộc sửa trước phát hành | Đã xử lý hết ở 5 Nhật ký lặp v1 → v2! |
| **4** | Thảm họa (*Catastrophe*) — không thể hoàn thành task | Đã xử lý hết (tỷ lệ hoàn thành v2 đạt `100%`!) |

---

## 10. Ánh xạ 10 Nielsen Usability Heuristics vào 5 Nhật ký lặp PawMatch

| Mã | Tên Heuristic | Áp dụng cụ thể trong PawMatch |
| :---: | :--- | :--- |
| **H1** | *Visibility of system status* | `Filters (3)`, `3 of 6 photos`, `Publishing · please wait`, `Available for adoption`, Timeline trạng thái đơn (`#1, #2, #3, #5`) |
| **H2** | *Match between system and the real world* | Nhãn tiếng Việt/Anh tự nhiên, chuỗi nhận nuôi đúng đời thực: tìm → xem → nộp đơn → chờ duyệt → hẹn gặp (`#3`) |
| **H3** | *User control and freedom* | Nút `Edit` từng phần ở `12 Review`, `Save Draft`, bỏ lưu/xóa từng filter, `Discard Confirmation` (`#2, #3, #5`) |
| **H4** | *Consistency and standards* | Đồng bộ cụm `07–07C`, đồng bộ icon Favorites liên màn, thống nhất mô hình lỗi & cấu trúc `18 Edit Post` (`#1, #2, #4`) |
| **H5** | *Error prevention* | Báo trước `JPG/PNG ≤ 10 MB`, `3 of 6`, form 2 bước + Review trước gửi, hộp thoại xác nhận trước khi hủy/xóa (`#4, #5`) |
| **H6** | *Recognition rather than recall* | Hiển thị sẵn chip lọc nhanh trên Home, điền sẵn dữ liệu cũ trên `18 Edit Post`, hiển thị bộ lọc đang bật (`#1`) |
| **H7** | *Flexibility and efficiency of use* | Nút `Show 4 pets` xem trước số kết quả, nhảy nhanh giữa các bước đơn và liên hệ đặt lịch `14H` (`#3`) |
| **H8** | *Aesthetic and minimalist design* | Bảng màu 60–30–10, giảm nhiễu ở màn Preview/Edit, chỉ hiện thông tin cần cho quyết định (`#5`) |
| **H9** | *Help users recognize, diagnose, and recover from errors* | Lỗi ngay tại trường (`10B`, `18F`) + banner cấp trang (`13A`, `16E`), giữ nguyên dữ liệu đã nhập, CTA `Retry submission` (`#4`) |
| **H10** | *Help and documentation* | Dòng hướng dẫn ngắn ngay ngữ cảnh: giới hạn ảnh, hướng dẫn kéo sắp xếp, dòng minh bạch người nhận dữ liệu |

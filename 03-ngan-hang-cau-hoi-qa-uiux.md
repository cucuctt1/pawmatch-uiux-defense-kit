# 03 · Ngân hàng 50 Câu hỏi Có thể bị Hỏi trong Bộ môn UI/UX & Bảo vệ Đồ án PawMatch

> Chia thành **8 nhóm chủ đề** bám sát giáo trình Thiết kế Giao diện (UEH) và đồ án **PawMatch (Nhóm 1)**.  
> Mỗi câu gồm: **Trả lời nhanh 20–30 giây** (nói trực tiếp trên lớp) + **Căn cứ / số liệu từ `Nhóm1.pdf` & Figma** + **Thành viên phụ trách**.

---

## Nhóm 1 · Phương pháp Thiết kế (UCD, PACT & Quy trình)

### Q01. Vì sao nhóm chọn User-Centered Design (UCD) thay vì GDD, ACD hay Lean UX thuần túy?
- **Trả lời nhanh:** Vì PawMatch phục vụ **2 nhóm người dùng có mục tiêu và rủi ro khác hẳn nhau** (người nhận nuôi vs người đăng bài). UCD giúp buộc chặt từng màn hình vào bằng chứng nghiên cứu (P1–P5 → Persona → Journey Map → Task Flow → 2 vòng test) thay vì thiết kế theo cảm tính. Nhóm vẫn mượn góc nhìn của GDD (mục tiêu Persona), ACD (tác vụ cốt lõi) và Lean UX (vòng lặp nhanh v1→v2).
- **Người trả lời:** Lê Trung Phong.

### Q02. Điểm khác biệt giữa kế hoạch ban đầu và thực tế khi triển khai UCD là gì?
- **Trả lời nhanh:** Kế hoạch ban đầu dự kiến làm nghiên cứu thực địa dài ngày và nhiều phiên đồng thiết kế (Contextual/Participatory Design). Thực tế, do thời lượng học phần, nhóm chuyển sang **khảo sát + phỏng vấn bán cấu trúc qua Google Meet + khung PACT** để đảm bảo dữ liệu nhất quán, truy vết được; đồng thời bù lại bằng **2 vòng kiểm thử độc lập**.
- **Người trả lời:** Lê Trung Phong.

### Q03. Khung PACT là gì và nhóm áp dụng PACT vào PawMatch như thế nào?
- **Trả lời nhanh:** **PACT** gồm 4 yếu tố: **P**eople (người dùng trẻ 19–22 tuổi nhận nuôi lần đầu & người đăng bài), **A**ctivities (tìm/lọc/lưu, điền & theo dõi đơn, đăng/sửa bài), **C**ontexts (dùng di động khi rảnh hoặc dễ bị gián đoạn giữa chừng khi đang học/làm), **T**echnologies (smartphone màn hình nhỏ, thao tác một tay bằng ngón cái, tải ảnh từ thư viện).
- **Người trả lời:** Lê Trung Phong / Hồ Duy Hải.

### Q04. Phân biệt UI và UX? Trong đồ án PawMatch, đâu là UX và đâu là UI?
- **Trả lời nhanh:** **UX** là toàn bộ trải nghiệm & luồng giải quyết vấn đề (phỏng vấn P1–P5, Persona, Journey Map, Sitemap 5 nhóm, chia form 2 bước, giữ dữ liệu khi gián đoạn). **UI** là lớp giao diện trực quan giúp thực thi UX đó (bảng màu `#126E68`/`#FAF8F4`, font Manrope + Inter, lưới 4/8pt, 6 component variants, vùng chạm 48px).
- **Người trả lời:** Lê Trung Phong.

### Q05. Tại sao trên một tài khoản duy nhất lại gộp cả vai trò nhận nuôi lẫn đăng bài?
- **Trả lời nhanh:** Trong thực tế cộng đồng yêu thú cưng, cùng một người hôm nay có thể tìm nhận nuôi, lúc khác lại cứu hộ và đăng tìm chủ mới. Gộp trên 1 tài khoản (Sitemap `1.0–5.0`) giúp giảm rào cản chuyển đổi tài khoản, trong khi tách rõ luồng `3.0 Nhận nuôi` và `4.0 Bài đăng` để không rối.
- **Người trả lời:** Lê Trung Phong.

---

## Nhóm 2 · Nghiên cứu Người dùng, Persona & Journey Map

### Q06. Tại sao nhóm chỉ phỏng vấn 5 người (P1–P5)? Có ít quá không?
- **Trả lời nhanh:** Phỏng vấn định tính bán cấu trúc nhằm tìm **mẫu hành vi và điểm đau lặp lại**, không nhằm thống kê đại diện dân số. Nhóm chủ động chọn đủ 2 nhóm vai trò (P1–P3 nhận nuôi, P4–P5 đăng bài) và thấy **3 insight cốt lõi lặp lại rất rõ** ngay từ 5 phiên này, sau đó còn kiểm chứng tiếp bằng 2 vòng usability test.
- **Người trả lời:** Hồ Duy Hải.

### Q07. Phỏng vấn bán cấu trúc (Semi-structured interview) khác gì khảo sát (Survey)?
- **Trả lời nhanh:** Khảo sát (Google Forms) thu dữ liệu định lượng rộng nhưng nông; phỏng vấn bán cấu trúc có bộ khung 9 câu hỏi mở (Phụ lục 4) nhưng cho phép đào sâu *tại sao* người dùng bỏ dở (ví dụ P2 kể tình huống đang điền đơn phải quay lại làm việc rồi không biết dữ liệu còn hay mất).
- **Người trả lời:** Hồ Duy Hải.

### Q08. Tại sao phải mã hóa ẩn danh P1–P5 (và U1–U3 ở vòng 2)?
- **Trả lời nhanh:** Theo nguyên tắc đạo đức nghiên cứu UX và bảo vệ quyền riêng tư (*Informed Consent & Anonymity*), việc mã hóa ẩn danh giúp người tham gia chia sẻ thật các khó khăn mà không ngại lộ danh tính, đồng thời vẫn truy vết được từng trích dẫn trong báo cáo.
- **Người trả lời:** Hồ Duy Hải.

### Q09. Persona khác gì với hồ sơ người dùng thật (P1–P5)? Vì sao cần cả Persona chính (Khang) và Persona phụ (Châu)?
- **Trả lời nhanh:** Persona không phải 1 cá nhân cụ thể mà là **hình mẫu tổng hợp** từ nhiều người phỏng vấn (Khang tổng hợp từ P1–P3; Châu từ P4–P5). Cần 2 Persona vì mục tiêu và rào cản của họ khác nhau: Khang sợ thiếu thông tin sức khỏe & không rõ trạng thái đơn; Châu sợ mất bài khi gián đoạn & khó chọn ảnh bìa.
- **Người trả lời:** Hồ Duy Hải.

### Q10. Trên User Journey Map, điểm trũng cảm xúc thấp nhất của Khang nằm ở đâu và nhóm xử lý ra sao?
- **Trả lời nhanh:** Cảm xúc chạm đáy ở **Giai đoạn 02 Đánh giá (40%)** và thấp nhất là **Giai đoạn 03 Điền đơn (18%)**. Nhóm chuyển trực tiếp thành 4 cơ hội: `YC01` (hồ sơ chăm sóc có cấu trúc), `YC02` (bộ lọc loại & khu vực), `YC03` (timeline trạng thái), và `YC04` (form 2 bước, giữ dữ liệu, review trước gửi).
- **Người trả lời:** Nguyễn Tuấn Khôi.

### Q11. Phát biểu vấn đề (Problem Statement) của nhóm dựa trên khung nào?
- **Trả lời nhanh:** Dựa trên khung **5W1H** (*Who*: người tìm nhận nuôi ít kinh nghiệm; *What*: khó đánh giá độ phù hợp & không rõ trạng thái đơn; *Where/When*: trong quá trình tìm hiểu, cân nhắc và nộp đơn; *Why*: thông tin phân tán, thiếu nhất quán; *How*: dẫn đến tốn thời gian xác minh và khó ra quyết định).
- **Người trả lời:** Nguyễn Tuấn Khôi.

### Q12. Bản đồ thấu cảm (Empathy Map — Editorial 13 trên Figma) giúp ích gì khi đã có Persona?
- **Trả lời nhanh:** Persona tóm tắt mục tiêu và rào cản ở mức tổng quan, còn Empathy Map đào sâu 4 chiều **Says – Thinks – Does – Feels**, giúp nhóm thấy rõ mâu thuẫn giữa hành vi và cảm xúc (ví dụ: bấm "Gửi đơn" xong nhưng trong đầu vẫn bất an không biết nên chờ hay nhắn tin trực tiếp).
- **Người trả lời:** Hồ Duy Hải / Nguyễn Tuấn Khôi.

---

## Nhóm 3 · IA, Competitive Audit, Ideation & Wireframe

### Q13. Khoảng trống cạnh tranh (Market Gap) mà PawMatch khai thác từ Competitive Audit là gì?
- **Trả lời nhanh:** *PetMatch Việt Nam* chuyên nhận nuôi nhưng thông tin sức khỏe chưa đều; *Passion Project* quy trình bài bản nhưng phụ thuộc shelter cố định; *Chợ Tốt/nhóm rao vặt* nhiều tin nhưng thiếu chuẩn hóa. PawMatch lấp khoảng trống bằng **trải nghiệm xuyên suốt 3 trong 1**: lọc theo điều kiện sống → đơn 2 bước & timeline trạng thái → quản lý bài đăng không mất dữ liệu.
- **Người trả lời:** Đỗ Sơn Thành.

### Q14. Câu hỏi "How Might We" (HMW) tốt cần đạt tiêu chí gì? Nhóm viết 3 câu HMW ra sao?
- **Trả lời nhanh:** HMW không quá rộng (mơ hồ) và không quá hẹp (ép sẵn 1 giải pháp UI cụ thể). Nhóm viết đúng 3 câu gắn 1–1 với 3 cơ hội từ Journey Map: (1) Khám phá & đánh giá phù hợp, (2) Nộp & theo dõi đơn từng bước, (3) Tạo, xem trước & quản lý bài đăng.
- **Người trả lời:** Nguyễn Tuấn Khôi / Đỗ Sơn Thành.

### Q15. Tại sao lại dùng Crazy 8 rồi mới Dot Voting? (Phân kỳ – Hội tụ là gì?)
- **Trả lời nhanh:** **Crazy 8** là bước **phân kỳ (Diverge)**: 5 thành viên vẽ độc lập 8 phác thảo nhanh trong 8 phút để không bị hiệu ứng đám đông (*groupthink*). **Dot Voting** là bước **hội tụ (Converge)**: cả nhóm chấm phiếu trên các nhóm chức năng và chốt quy ước **≥ 3 phiếu = trọng tâm** (chọn 11 phương án trọng tâm).
- **Người trả lời:** Đỗ Sơn Thành.

### Q16. [Câu hỏi xoáy] Tại sao "Nhãn xác minh nguồn", "Màn hình gửi thành công riêng" và "Lưu nháp độc lập" chỉ được 2 phiếu (Không chọn trọng tâm) nhưng vẫn xuất hiện trong app?
- **Trả lời nhanh:** "Không chọn trọng tâm" nghĩa là **không dành 1 Solution Sketch riêng** vì không phải điểm tạo khác biệt cốt lõi, chứ không phải bỏ hẳn khỏi sản phẩm. Chúng vẫn được giữ ở vai trò **chức năng bổ trợ** đúng chỗ (`13 Application Success`, nút `Save Draft` trong `18 Edit Post`, thông tin xác minh trong `08 Pet Detail`) để bảo toàn tính hoàn chỉnh của luồng.
- **Người trả lời:** Đỗ Sơn Thành.

### Q17. Tại sao cần dựng Wireframe Low-fi (Draw.io) trước khi lên High-fi Figma?
- **Trả lời nhanh:** Wireframe mức thấp loại bỏ màu sắc và ảnh đẹp để nhóm và người kiểm thử tập trung hoàn toàn vào **cấu trúc thông tin, thứ tự ưu tiên, nhãn và luồng CTA** — giúp sửa lỗi luồng rất rẻ trước khi tốn công vẽ High-fi.
- **Người trả lời:** Đỗ Sơn Thành.

### Q18. Sitemap (IA) của PawMatch có bao nhiêu cấp và thiết kế theo kiểu cấu trúc nào?
- **Trả lời nhanh:** Thiết kế theo cấu trúc **phân cấp nông (Flat/Shallow Hierarchy)** gồm **5 nhánh chính (`1.0–5.0`)**, độ sâu tối đa 2–3 bước chạm từ màn hình chính (ví dụ `2.1 Home → 2.4 Pet Detail → 3.1 Form`), giúp giảm thời gian tìm kiếm và tránh người dùng bị lạc.
- **Người trả lời:** Lê Trung Phong / Nguyễn Tuấn Khôi.

---

## Nhóm 4 · Hệ thống Thiết kế (Design System, Màu, Font, Grid, Component)

### Q19. Tại sao nhóm chọn màu chủ đạo là Deep Teal `#126E68` và nền Warm Cream `#FAF8F4`?
- **Trả lời nhanh:** Với ứng dụng nhận nuôi thú cưng, **Teal `#126E68`** mang lại cảm giác tin cậy, chăm sóc, bình tĩnh (tránh cảm giác giục giã mua bán như màu cam/đỏ gắt); nền **Warm Cream `#FAF8F4`** ấm áp và dịu mắt hơn trắng tinh `#FFFFFF` khi đọc hồ sơ dài, đồng thời giúp thẻ trắng `#FFFFFF` nổi bật tự nhiên.
- **Người trả lời:** Đỗ Sơn Thành / Lê Trung Phong.

### Q20. Quy tắc 60–30–10 được áp dụng cụ thể ra sao trong PawMatch?
- **Trả lời nhanh:** **60%** diện tích là nền `#FAF8F4` (Canvas), **30%** là thẻ trắng `#FFFFFF` và các màu trung tính (`#DEDCD3`, `#F0EBE3`), **10%** là màu nhấn Primary Teal `#126E68` chỉ dùng cho CTA chính, link và trạng thái active.
- **Người trả lời:** Đỗ Sơn Thành.

### Q21. Hãy nêu công thức tính tỷ lệ tương phản WCAG và chứng minh nút chính của PawMatch đạt chuẩn?
- **Trả lời nhanh:** Công thức là $CR = \frac{L_1 + 0.05}{L_2 + 0.05}$ với $L = 0.2126 R_{lin} + 0.7152 G_{lin} + 0.0722 B_{lin}$. Với nút chính chữ trắng `#FFFFFF` ($L_1=1.0$) trên nền `#126E68` ($L_2=0.1228$), $CR = 1.05 / 0.1728 = \mathbf{6.08:1}$, vượt chuẩn **WCAG AA (`≥ 4.5:1`)**. Chữ chính `#203A35` trên `#FAF8F4` đạt **`11.52:1` (AAA)**.
- **Người trả lời:** Nguyễn Minh Thức / Đỗ Sơn Thành.

### Q22. Tại sao dùng 2 họ font Manrope và Inter? Tỷ lệ line-height nhóm chọn là bao nhiêu?
- **Trả lời nhanh:** Cả hai đều miễn phí (**SIL OFL 1.1**) và hỗ trợ dấu tiếng Việt sắc nét. **Manrope Bold** có nét bo tròn nhẹ, thân thiện cho tiêu đề (`32/24/18px`, line-height `1.25–1.44`); **Inter** có chiều cao x-height lớn, cực kỳ dễ đọc ở cỡ nhỏ trên di động (`16/14/12px`, line-height `1.43–1.50`).
- **Người trả lời:** Đỗ Sơn Thành.

### Q23. Vì sao chọn hệ lưới 4pt base nhưng ưu tiên bội số 8pt?
- **Trả lời nhanh:** Màn hình di động phổ biến đều có kích thước và hệ số nhân (`@1x, @2x, @3x`) chia hết cho 4 và 8, tránh bị mờ nửa pixel (*sub-pixel rendering*). Dùng `4/8/12px` cho chi tiết nhỏ trong component (icon–label, chip) và `16/24/32/48px` cho bố cục lớn giúp nhịp thị giác đồng đều trên toàn app.
- **Người trả lời:** Đỗ Sơn Thành / Lê Trung Phong.

### Q24. Component Library có tác dụng gì? Nhóm xây dựng bao nhiêu nhóm component?
- **Trả lời nhanh:** Đóng vai trò **Single Source of Truth** (một nguồn sự thật duy nhất) bằng Figma Variants & Auto Layout: sửa 1 component gốc là đồng bộ toàn bộ 3 Prototype lẻ và Prototype tổng. Nhóm xây **6 nhóm component**: Button, Form Input, Favorite Control, Application Status Chip, Photo Upload Card, Bottom Navigation Item.
- **Người trả lời:** Lê Trung Phong.

### Q25. Tại sao trong `Nhóm1.pdf` (Phụ lục 2) lại có thêm font Roboto và SF Pro ngoài Manrope/Inter?
- **Trả lời nhanh:** Nhóm khai báo trung thực: **Manrope & Inter** là 2 font chính của hệ thống PawMatch; **SF Pro** chỉ dùng cho thanh trạng thái iOS (giờ `9:41`, pin, sóng) để mô phỏng thiết bị thật; còn **Roboto** xuất hiện trong một vài component Material chuẩn được tái sử dụng.
- **Người trả lời:** Lê Trung Phong / Nguyễn Minh Thức.

---

## Nhóm 5 · 3 Task Flows, Luật UI/UX & Quyết định Màn hình

### Q26. Fitts's Law được áp dụng cụ thể ở màn hình nào trong PawMatch?
- **Trả lời nhanh:** Rõ nhất ở **`08 Pet Detail`** và **Bottom Navigation Bar**: hai nút `Save to Favorites` và `Apply to Adopt` được cố định ở đáy màn hình trong vùng với của ngón cái (giảm khoảng cách $D$) và làm nút lớn rộng toàn màn hình, cao $\ge 48\text{px}$ (tăng độ rộng $W$), giúp giảm thời gian di chuyển $MT = a + b \log_2(2D/W)$.
- **Người trả lời:** Nguyễn Tuấn Khôi.

### Q27. Hick's Law được áp dụng cụ thể ở đâu?
- **Trả lời nhanh:** Ở **`05 Home`** (chỉ hiện 4 chip lọc nhanh *Dogs, Cats, Small Pets, Near Me* thay vì toàn bộ bộ lọc), ở **Bottom Nav** (5 mục chính), và ở **Task 2** (chia biểu mẫu dài thành **2 bước** `10–11` + màn Review `12`) để giảm số lựa chọn đồng thời $n$ và giảm tải nhận thức $RT = a + b \log_2(n+1)$.
- **Người trả lời:** Nguyễn Tuấn Khôi.

### Q28. Vì sao ở `08 Pet Detail`, nút "Apply to Adopt" lại nổi bật hơn nút "Save to Favorites"?
- **Trả lời nhanh:** Theo **Visual Hierarchy** và phân cấp nút (**Primary vs Secondary Button**): mỗi màn hình chỉ nên có **1 hành động chính (Primary CTA)** mang màu `#126E68` là `Apply to Adopt` để dẫn dắt chuyển đổi; hành động phụ `Save to Favorites` dùng kiểu Secondary viền mảnh để tránh cạnh tranh thị giác.
- **Người trả lời:** Hồ Duy Hải / Nguyễn Tuấn Khôi.

### Q29. Màn hình `12 Review Application` áp dụng những nguyên tắc UX nào?
- **Trả lời nhanh:** 3 nguyên tắc: (1) **Error Prevention** (H5) — cho kiểm tra toàn bộ thông tin trước khi bấm gửi; (2) **User Control & Freedom** (H3) — nút `Edit` ở từng mục giúp sửa đúng chỗ mà không nhập lại từ đầu; (3) **Transparency / Privacy by Design** — dòng *"Submitting sends these answers to Alex Rivera"* nói rõ ai sẽ nhận dữ liệu cá nhân.
- **Người trả lời:** Nguyễn Tuấn Khôi.

### Q30. Màn hình `16 Add Pet Photos` giải quyết nỗi đau nào của Persona Châu?
- **Trả lời nhanh:** Giải quyết 2 nỗi đau từ P4–P5: không biết tải được bao nhiêu ảnh và khó chọn ảnh bìa. Màn hình hiện rõ **`3 of 6 photos`** (H1), gắn nhãn **`Cover photo`** ngay trên ảnh đầu, báo trước quy định **`JPG/PNG ≤ 10 MB`** (H5), và hỗ trợ kéo-thả sắp xếp (*Direct Manipulation*).
- **Người trả lời:** Đỗ Sơn Thành / Nguyễn Tuấn Khôi.

### Q31. Màn hình `18 Edit Post` áp dụng Jakob's Law và Recognition rather than recall như thế nào?
- **Trả lời nhanh:** **Jakob's Law / Consistency (H4):** Tái sử dụng y hệt bố cục của luồng tạo bài nên người dùng không phải học lại. **Recognition > Recall (H6):** Tự động điền sẵn toàn bộ dữ liệu đã xuất bản và giữ nguyên 4 ảnh + ảnh bìa hiện có, người dùng chỉ cần sửa đúng phần muốn thay đổi.
- **Người trả lời:** Đỗ Sơn Thành / Nguyễn Tuấn Khôi.

### Q32. Tại sao cần có cả 1 Prototype tổng và 3 Prototype lẻ trên Figma?
- **Trả lời nhanh:** 3 Prototype lẻ (Task 1, Task 2, Task 3) giúp chạy **usability test từng kịch bản độc lập** nhanh, có điểm bắt đầu rõ ràng và không bị nhiễu khi đo thời gian; còn **Prototype tổng UIUX** chứng minh cả 3 luồng dùng chung 1 hệ component và ngôn ngữ giao diện đồng nhất.
- **Người trả lời:** Lê Trung Phong.

---

## Nhóm 6 · Accessibility (WCAG 2.1) & Đạo đức Thiết kế

### Q33. Nhóm đã kiểm tra những tiêu chí WCAG 2.1 cụ thể nào?
- **Trả lời nhanh:** 6 tiêu chí trọng tâm: **1.4.3** (*Contrast Minimum* ≥ 4.5:1), **1.4.11** (*Non-text Contrast* ≥ 3:1 — viền `#7D857E` đạt `3.80:1`), **1.4.1** (*Use of Color* — không chỉ dùng màu), **2.5.8** (*Target Size* — vùng chạm `48×48px`), **3.3.1** (*Error Identification* — lỗi tại trường), và **3.3.2** (*Labels or Instructions*).
- **Người trả lời:** Nguyễn Minh Thức.

### Q34. Giải thích tiêu chí WCAG 1.4.1 (Use of Color) — nếu người dùng bị mù màu đỏ–xanh lục thì dùng PawMatch có được không?
- **Trả lời nhanh:** Hoàn toàn được. Mọi trạng thái trên PawMatch (`Approved`, `Pending`, `Reviewing`, `Error/Rejected`, `Saved`, `Cover photo`) đều kết hợp **3 kênh tín hiệu**: Màu sắc + **Biểu tượng (Icon)** + **Nhãn chữ (Text label)**. Bottom Nav cũng luôn có nhãn chữ bên dưới icon.
- **Người trả lời:** Nguyễn Minh Thức.

### Q35. Dark Pattern là gì? Nhóm tránh Dark Pattern trong PawMatch như thế nào?
- **Trả lời nhanh:** Dark Pattern là thủ thuật giao diện đánh lừa hoặc gây áp lực tâm lý ép người dùng hành động bất lợi (như đồng hồ đếm ngược giả, nút hủy ẩn mờ). PawMatch **không dùng đồng hồ đếm ngược hay thông báo khan hiếm giả** để thúc ép nhận nuôi (vì nhận nuôi thú cưng cần quyết định có trách nhiệm), luôn ghi rõ người nhận dữ liệu và luôn có hộp thoại *Discard changes?* trước khi mất dữ liệu.
- **Người trả lời:** Nguyễn Minh Thức / Nguyễn Tuấn Khôi.

### Q36. [Câu hỏi xoáy] Thao tác kéo-thả sắp xếp ảnh ở `16 Add Pet Photos` có vi phạm WCAG 2.5.7 (Dragging Movements) không?
- **Trả lời nhanh:** Có, đây là điểm nhóm đã tự phát hiện và **ghi nhận trung thực ở mục 7.4 Backlog (Mức nghiêm trọng 2)**! Hiện tại Figma mới mô phỏng kéo-thả; trong bản cải tiến tiếp theo, nhóm đề xuất bổ sung **nút di chuyển trái/phải hoặc menu đổi thứ tự** để người dùng hạn chế vận động hoặc dùng bàn phím vẫn thao tác được bằng 1 chạm.
- **Người trả lời:** Nguyễn Minh Thức.

---

## Nhóm 7 · Usability Testing, 10 Nielsen Heuristics & 5 Nhật ký lặp

### Q37. Tại sao Vòng 1 lại test chéo với Nhóm 2, còn Vòng 2 mới test với người dùng mục tiêu?
- **Trả lời nhanh:** Vòng 1 (kiểm thử chéo 5 bạn Nhóm 2) giúp phát hiện nhanh các lỗi cấu trúc, lỗi liên kết prototype và lỗi heuristic cơ bản trước khi tiêu tốn thời gian của người dùng thật (*discount usability testing*). Sau khi sửa 5 lỗi lớn lên v2, Vòng 2 test với người dùng mục tiêu không hướng dẫn để xác nhận hiệu quả thực tế.
- **Người trả lời:** Nguyễn Minh Thức.

### Q38. Kỹ thuật Think-Aloud trong Vòng 2 là gì và vì sao người điều phối không được hướng dẫn?
- **Trả lời nhanh:** **Think-Aloud** yêu cầu người dùng vừa thao tác vừa nói thành tiếng suy nghĩ (*"mình đang tìm nút lọc ở đâu..."*), giúp nhóm bắt được nguyên nhân gốc của sự do dự. Không hướng dẫn để tránh làm lệch (*bias*) thời gian hoàn thành và tỷ lệ thành công thật của giao diện.
- **Người trả lời:** Nguyễn Minh Thức / Lê Trung Phong.

### Q39. Tại sao 5 người test mỗi vòng lại đủ để đánh giá? (Chứng minh bằng công thức)
- **Trả lời nhanh:** Theo **Nielsen's 5-User Rule**: $P(n) = 1 - (1 - L)^n$ với $L \approx 0.31$. Khi $n = 5$, $P(5) = 1 - 0.69^5 \approx \mathbf{84.4\% \approx 85\%}$ lỗi khả dụng trọng yếu đã lộ diện. Chia 10 người thành 2 vòng × 5 người (đo–sửa–đo lại) hiệu quả hơn nhiều so với test 10 người cùng lúc trên v1.
- **Người trả lời:** Nguyễn Minh Thức.

### Q40. SEQ là gì? Điểm SEQ tăng từ `4,1 → 5,8/7` có ý nghĩa gì?
- **Trả lời nhanh:** **SEQ (Single Ease Question)** là câu hỏi duy nhất ngay sau mỗi task: *"Nhìn chung, tác vụ vừa rồi dễ hay khó?"* trên thang 1–7. Điểm trung bình ngành là khoảng `5,3–5,5/7`. PawMatch tăng từ `4,1` (dưới trung bình) lên **`5,8/7`** (vượt chuẩn ngành ở cả 3 task: `6,1`, `5,8`, `5,5`).
- **Người trả lời:** Nguyễn Minh Thức.

### Q41. [Câu hỏi xoáy] Báo cáo mục 7.1 có ghi đo thang điểm SUS ở Vòng 2, vậy công thức SUS tính ra sao và tại sao bảng 7.2 chỉ hiện SEQ?
- **Trả lời nhanh:** Công thức chuẩn **SUS** (Brooke, 1996) là $\text{SUS} = 2.5 \times [\sum_{\text{lẻ}}(x_i-1) + \sum_{\text{chẵn}}(5-x_j)]$ (thang 0–100, chuẩn trung bình = `68`). Bảng 7.2 trình bày **số liệu theo từng task** (Hoàn thành, Thời gian, SEQ) để so sánh trực tiếp 1–1 giữa v1 và v2, còn SUS là điểm đánh giá **tổng thể toàn phiên** chỉ đo sau khi kết thúc Vòng 2 nên không tách theo từng task.
- **Người trả lời:** Nguyễn Minh Thức.

### Q42. Trong 3 Task, Task nào cải thiện mạnh nhất từ v1 → v2 và nhờ thay đổi cụ thể nào?
- **Trả lời nhanh:** **Task 3 (Tạo & quản lý bài đăng)** cải thiện mạnh nhất: hoàn thành tăng `60% → 100%`, thời gian giảm **`22 giây` (`70s → 48s`, giảm `31,4%`)**. Nhờ Nhật ký lặp **#4 & #5**: chuẩn hóa Content Lifecycle, báo rõ `3 of 6 photos`, thông báo lỗi rõ `Resolve upload to continue` / `Fix errors to continue`, trạng thái `Publishing · please wait` và hộp thoại `Discard Confirmation`.
- **Người trả lời:** Nguyễn Minh Thức / Đỗ Sơn Thành.

### Q43. Giải thích cụ thể cải tiến "Apply" → "Show 4 pets" ở Nhật ký lặp #1?
- **Trả lời nhanh:** Nút *"Apply"* chung chung không cho người dùng biết sau khi bấm có kết quả nào không (dễ rơi vào ngõ cụt *No Results*). Đổi thành **`Show 4 pets`** đáp ứng **Nielsen H1 (Visibility of system status)** và **H5 (Error prevention)** — báo trước chính xác số thú cưng khớp bộ lọc ngay trong Bottom Sheet `07C`.
- **Người trả lời:** Hồ Duy Hải / Nguyễn Minh Thức.

### Q44. Mô hình phục hồi lỗi thống nhất ở Nhật ký lặp #4 có quy tắc gì?
- **Trả lời nhanh:** Gồm 4 quy tắc áp dụng xuyên suốt mọi flow (`10B`, `13A`, `16E`, `18F` — đạt **H4, H5, H9**): (1) Lỗi nhập liệu hiện **ngay tại đúng trường**; (2) Lỗi hệ thống/mạng dùng **banner cấp trang**; (3) **Giữ nguyên toàn bộ dữ liệu hợp lệ** đã nhập; (4) Luôn có **CTA phục hồi rõ ràng** (`Retry submission`, `Edit`, `Resolve upload to continue`).
- **Người trả lời:** Nguyễn Minh Thức.

### Q45. Nhật ký lặp #3 nói về "Closure của task flow" — điều này nghĩa là gì?
- **Trả lời nhanh:** *Closure* là cảm giác hoàn tất trọn vẹn sau khi làm xong một tác vụ quan trọng. Ở v1, nộp đơn xong người dùng bị "hẫng" không biết làm gì tiếp. Ở v2, nhóm nối kín chuỗi đến tận màn **`14H Meeting Request Sent`** (theo dõi trạng thái → liên hệ → đặt lịch → xác nhận yêu cầu gặp mặt).
- **Người trả lời:** Nguyễn Minh Thức / Nguyễn Tuấn Khôi.

---

## Nhóm 8 · Backlog, Làm việc nhóm, Giấy phép & Minh bạch AI

### Q46. Tại sao có 5 vấn đề đã phát hiện (Mục 7.4) mà nhóm không sửa hết trước khi nộp?
- **Trả lời nhanh:** Nhóm ưu tiên theo **Nielsen Severity Rating (0–4)**: tất cả lỗi Mức 3–4 (gây cản trở hoàn thành task) đều đã được xử lý triệt để nên tỷ lệ hoàn thành v2 đạt `100%`. 5 mục còn lại đều ở **Mức 1–2** (thẩm mỹ/nhỏ) hoặc vượt phạm vi mô phỏng của Figma (độ trễ tải ảnh thật, nhánh thương lượng lịch đa chiều), nên được đưa vào **Backlog** có lý do rõ ràng.
- **Người trả lời:** Nguyễn Minh Thức.

### Q47. [Câu hỏi xoáy] Phụ lục 2 ghi 8 ảnh raster (6 ảnh thú cưng + 2 ảnh persona) chưa có URL giấy phép trong metadata Figma — nhóm giải thích sao?
- **Trả lời nhanh:** Nhóm kiểm tra kỹ metadata và **khai báo trung thực** thay vì bịa nguồn. Toàn bộ font (Manrope, Inter, Roboto — SIL OFL 1.1) và icon (Material Symbols — Apache 2.0, Lucide — ISC) đều có giấy phép mở đầy đủ; riêng 8 ảnh minh họa trong prototype phục vụ mục đích học thuật nội bộ và nếu đưa lên sản phẩm thật sẽ thay bằng ảnh chụp thật từ người dùng / ảnh có bản quyền thương mại rõ ràng.
- **Người trả lời:** Lê Trung Phong.

### Q48. Nhóm có dùng AI không? Làm sao chứng minh nhóm không "nhờ AI làm hết"?
- **Trả lời nhanh:** Có, và nhóm khai báo minh bạch ở Phụ lục 1 & Slide 36: **Figma Agent** hỗ trợ rà soát đồng bộ UI, **ChatGPT/Codex** hỗ trợ đối chiếu heuristic, **Gemini** hỗ trợ rút gọn câu chữ tiếng Việt; **không dùng ảnh AI trên slide**. Toàn bộ phỏng vấn P1–P5, 2 vòng usability test với người dùng thật, Dot Voting và quyết định chỉnh sửa cuối cùng trên Figma đều do 5 thành viên trực tiếp thực hiện và kiểm chứng.
- **Người trả lời:** Lê Trung Phong (hoặc bất kỳ thành viên nào).

### Q49. Nếu được làm lại đồ án này từ đầu, điều lớn nhất nhóm sẽ làm khác là gì?
- **Trả lời nhanh:** 3 điều: (1) Chia mốc tiến độ đều ngay từ tuần đầu và chốt sớm quy ước đặt tên màn hình/component giữa FigJam – Figma – báo cáo; (2) Chạy **nhiều vòng test ngắn sớm hơn** ngay từ wireframe thay vì đợi prototype gần xong; (3) Kiểm tra Accessibility (tương phản, vùng chạm, kéo-thả) song song ngay từ bước Design System.
- **Người trả lời:** Lê Trung Phong / Nguyễn Minh Thức.

### Q50. Bản thân bộ slide thuyết trình của nhóm có áp dụng nguyên tắc UI/UX nào không? ("Dogfooding")
- **Trả lời nhanh:** Có! Chính bộ 36 slide Canva cũng áp dụng đúng Design System của PawMatch: quy tắc màu **60–30–10** (`#FAF8F4` / `#FFFFFF` / `#126E68`), tương phản **WCAG AA/AAA** (`11,52:1` & `6,08:1`), lưới **8pt** (lề `96px = 12×8`), font Manrope + Inter, hạn chế 3–5 cụm thông tin mỗi slide (**Hick's Law**), thanh tiến độ 6 đoạn ở footer (**Nielsen H1 — Visibility of system status**), và 100% hình thật từ Figma/Draw.io (0 ảnh AI).
- **Người trả lời:** Lê Trung Phong / Nguyễn Minh Thức.

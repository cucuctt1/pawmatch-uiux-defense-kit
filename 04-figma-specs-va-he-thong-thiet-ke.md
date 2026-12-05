# 04 · Thông số Kỹ thuật Trích xuất Trực tiếp từ Figma `Projet UI/UX`

> Toàn bộ thông số dưới đây được đọc trực tiếp (read-only) từ file Figma **`Projet UI/UX`** (node gốc `352:4591` — *PawMatch - Thông tin đồ án*) kết hợp đối chiếu với báo cáo `Nhóm1.pdf`.

---

## 1. Cấu trúc 5 Trang Editorial Case Study trên Figma (`352:4591`)

| Trang (Page) | ID | Số khung | Danh sách khung nội dung (Frames / Sections) |
| :--- | :---: | :---: | :--- |
| **01 · Nền tảng dự án** | `538:4641` | 6 | `00 Case Study`, `Divider 01`, `Editorial 01 Tổng quan`, `02 Tổng quan nghiên cứu`, `04 PACT`, `05 Phân tích rủi ro` |
| **02 · Nghiên cứu UX** | `538:4642` | 4 | `Divider 02`, `Editorial 06 Phương pháp thiết kế (495:4635)`, `07 Phân tích nhu cầu`, `08 Tình huống & insight` |
| **03 · Hiểu người dùng** | `538:4643` | 4 | `Divider 03`, `Editorial 09 Câu chuyện người dùng`, `10 Phát biểu vấn đề (495:6017)`, `11 Phỏng vấn người dùng` |
| **04 · Thiết kế trải nghiệm** | `538:4644` | 6 | `Divider 04`, `Editorial 12 Hành trình người dùng (628:17)`, `13 Bản đồ thấu cảm`, `14 Persona P-A Khang (487:4644)`, `14B Persona P-B Châu (498:4636)`, `15 Luồng tác vụ` |
| **05 · Kiểm chứng & bàn giao** | `538:4645` | 10 | `Divider 05`, `Editorial 16 Kiến trúc thông tin (495:6864)`, `17 Audit·HMW·Ideation`, `18 Hệ thống thiết kế`, `19 Ba task flow`, `20 Accessibility & đạo đức`, `21 Kiểm thử khả dụng`, `22 Nhật ký lặp & tồn đọng`, `23 Tự đánh giá & đóng góp`, `24 Phụ lục & liên kết` |

---

## 2. Figma Text Styles & Elevation Tokens (Trích xuất từ `get_styles`)

### 2.1. Mobile App Typography (`PawMatch/*` & `Campus/*`)
| Style Name | Font Family | Weight | Font Size | Line Height | Tỷ lệ |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `PawMatch/Heading/Display` | Manrope | Bold `700` | `32px` | `40px` | `1.25` |
| `PawMatch/Heading/Title` | Manrope | Bold `700` | `24px` | `32px` | `1.33` |
| `PawMatch/Heading/Section` | Manrope | Bold `700` | `18px` | `26px` | `1.44` |
| `PawMatch/Body/Regular` | Inter | Regular `400` | `16px` | `24px` | `1.50` |
| `PawMatch/Label/Action` | Inter | SemiBold `600` | `14px` | `20px` | `1.43` |
| `PawMatch/Caption/Metadata` | Inter | Medium `500` | `12px` | `18px` | `1.50` |

### 2.2. Editorial / Documentation Typography
| Style Name | Font Family | Weight | Font Size | Line Height |
| :--- | :--- | :---: | :---: | :---: |
| `PawMatch/Editorial/Display` | Manrope | Bold `700` | `68px` | `76px` |
| `PawMatch/Editorial/Section` | Manrope | Bold `700` | `40px` | `48px` |
| `PawMatch/Editorial/Quote` | Manrope | Bold `700` | `30px` | `42px` |
| `PawMatch/Editorial/Card Title` | Manrope | Bold `700` | `24px` | `32px` |
| `PawMatch/Editorial/Body` | Inter | Regular `400` | `18px` | `28px` |
| `PawMatch/Editorial/Label` | Inter | SemiBold `600` | `14px` | `20px` |
| `PawMatch/Editorial/Caption` | Inter | Medium `500` | `13px` | `18px` |

### 2.3. Elevation & Shadow Tokens
| Token | Type | Offset `(x, y)` | Blur Radius | Spread | Color (RGBA) |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `PawMatch/Elevation/E1 Raised` | `DROP_SHADOW` | `(0, 2)` | `8px` | `0` | `rgba(32, 58, 53, 0.08)` |
| `PawMatch/Elevation/E2 Floating` | `DROP_SHADOW` | `(0, 8)` | `24px` | `0` | `rgba(32, 58, 53, 0.12)` |

---

## 3. Component Library (`660:4641` & `151:69171`)

| # | Component | Variants / States | Màn hình sử dụng |
| :---: | :--- | :--- | :--- |
| 1 | **Button** | `Primary · Secondary · Ghost` × `Default · Pressed · Disabled · Loading` | `03, 04, 08, 10–12, 15–18` |
| 2 | **Form Input** | `Empty · Filled · Focused · Error · Disabled` | `03, 04, 10–11, 15, 18` |
| 3 | **Favorite Control** | `Unsaved · Saved` | `05, 06, 07, 08, 09` |
| 4 | **Application Status Chip** | `Pending · Reviewing · Approved · Rejected` | `13, 14, 19` |
| 5 | **Photo Upload Card** | `Empty · Uploaded · Uploading · Error` | `16, 17, 18` |
| 6 | **Bottom Navigation Item** | `Active · Inactive · Unread` (luôn có nhãn chữ) | `05, 09, 14, 18, 19, 20` |

---

## 4. Bản đồ Mã Màn hình & Node Đối chiếu v1 → Final trên Figma

- **Màn hình cốt lõi (`01–20`):**
  - `03 Login`, `04 Sign up`
  - `05 Home/Explore` (`151:31040`), `06 Swipe Explore`, `07 Search Results` (`07A Applied Filters`, `07B No Results`, `07C Filter Bottom Sheet`), `08 Pet Detail` (`151:31456`), `09 Favorites` (`09A Empty`, `09C/09D Removed`)
  - `10–11 Adoption Form` (`10B Form Error`), `12 Review Application` (`151:32037`), `13 Application Success` (`13A Submit Failed`), `14 My Applications` (`14H Meeting Request Sent`)
  - `15 Share a Pet`, `16 Add Pet Photos` (`213:507`, `16E Upload Failed`), `17 Post Preview`, `18 My Posts / Edit Post` (`264:48`, `18F Validation Error`)
  - `19 Notifications`, `20 Profile`
- **Cặp Node so sánh v1 → Final (trong báo cáo mục 7.3):**
  - Tìm kiếm không có kết quả: `705:13820` (v1) → `558:5244` (Final)
  - Bộ lọc tìm kiếm: `705:13890` (v1) → `558:5314` (Final)
  - Nộp đơn thất bại: `705:17253` (v1) → `558:8038` (Final)
  - Đăng ảnh thất bại: `705:20098` (v1) → `558:9152` (Final)
  - Lỗi tính hợp lệ bài đăng: `705:21563` (v1) → `558:10617` (Final)
  - Xem trước bài đăng: `705:20471` (v1) → `558:9525` (Final)
  - Chỉnh sửa bài viết: `705:21390` (v1) → `558:11029` (Final)

---

## 5. Tài nguyên & Giấy phép (Phụ lục 2)
- **Fonts:** `Manrope`, `Inter`, `Roboto` (**SIL Open Font License 1.1**); `SF Pro` (**Apple Design Resources License** — chỉ dùng cho iOS status bar mô phỏng).
- **Icons:** `Material Symbols` (**Apache License 2.0**); `Lucide Icons` (**ISC**, một số kế thừa Feather **MIT**); ký hiệu văn bản (`♡, ♥, ✓, ×, ＋, ↕, ‹`).
- **Hình ảnh:** 8 ảnh raster nhúng trong Figma (6 ảnh thú cưng + 2 ảnh chân dung persona) phục vụ mục đích đồ án học thuật.

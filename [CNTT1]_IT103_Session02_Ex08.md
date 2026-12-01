Dưới đây là toàn bộ nội dung bài làm hoàn chỉnh cho bài tập **`[Tên Lớp]_IT103_Session02_Ex08`** (*Thiết kế hệ thống chữ cho màn hình hóa đơn chuyến đi*), được đặt sẵn trong các khung mã nguồn có nút **Copy** ở góc trên bên phải để bạn nhấn sao chép nhanh và dán thẳng vào bảng FigJam.

---

### PHẦN 1: KHU VỰC REPORT (Bấm Copy dán vào Section `Report` trên FigJam)

```text
========================================================================
KHU VỰC REPORT — [Tên Lớp]_IT103_Session02_Ex08
========================================================================

BƯỚC 1: GÁN 5 TẦNG CHỮ & TÍNH LINE-HEIGHT (8 NỘI DUNG BẮT BUỘC)
- Quy tắc line-height (làm tròn số nguyên px):
  + Tầng trên 16px (H1: 32px, H2: 24px, H3: 20px): hệ số từ 1,2 đến 1,35 lần cỡ chữ.
  + Tầng <= 16px (Body: 16px, Caption: 12px): hệ số từ 1,4 đến 1,6 lần cỡ chữ.

1. Tổng thanh toán (68.400đ) -> Tầng H1 (32px) | Line-height: 32 x 1,25 = 40px (hệ số 1,25).
2. Tên tài xế (Lê Quang Minh) -> Tầng H2 (24px) | Line-height: 24 x 1,25 = 30px (hệ số 1,25).
3. Biển số xe (30K-108.01) -> Tầng H3 (20px - Font Monospace) | Line-height: 20 x 1,3 = 26px (hệ số 1,3).
4. Lộ trình (85 Hàng Nón đến Sân bay Nội Bài) -> Tầng H3 (20px) | Line-height: 20 x 1,3 = 26px (hệ số 1,3).
5. Dòng cước (Cước 12 km: 57.000đ) -> Tầng Body (16px) | Line-height: 16 x 1,5 = 24px (hệ số 1,5).
6. Dòng phụ phí (Phụ phí giờ cao điểm x1.2: +11.400đ) -> Tầng Body (16px) | Line-height: 16 x 1,5 = 24px (hệ số 1,5).
7. Mã chuyến (GR-20108K) -> Tầng Caption (12px - Font Monospace) | Line-height: 12 x 1,5 = 18px (hệ số 1,5).
8. Ghi chú (Hóa đơn điện tử đã gửi về email của bạn) -> Tầng Caption (12px) | Line-height: 12 x 1,5 = 18px (hệ số 1,5).

(Kiểm tra tính toán: Cước gốc 57.000đ x 1,2 = 68.400đ -> Phụ phí giờ cao điểm là +11.400đ).

------------------------------------------------------------------------
BƯỚC 3: KIỂM TRA MÃ ĐỊNH DANH & ĐẾM KÝ TỰ DỄ NHẦM (GR-20108K)
- Số ký tự dễ nhầm (0, O, 1, I) trong mã chuyến "GR-20108K": Có tổng cộng 3 ký tự dễ nhầm, bao gồm:
  + Hai chữ số "0" (ở vị trí thứ 4 và vị trí thứ 6).
  + Một chữ số "1" (ở vị trí thứ 5).
  + Không có chữ cái "O" và "I" viết hoa.
- Tác dụng của font Monospace (JetBrains Mono / Roboto Mono): Các ký tự có độ rộng bằng nhau giúp thẳng hàng khi đối chiếu; số "0" có gạch chéo/chấm tâm phân biệt rõ với chữ "O", số "1" có chân đế rõ ràng không bị nhầm với chữ "I" hay chữ "l", giúp Quỳnh kiểm tra mã chuyến và biển số 30K-108.01 chính xác ngay từ lần nhìn đầu.

------------------------------------------------------------------------
BƯỚC 4: THỬ NGHIỆM VỚI ỨNG DỤNG CỦA BẠN — MÀN HÌNH "HÓA ĐƠN ĐƠN HÀNG" (SHOPEEFOOD / ĐẶT ĐỒ ĂN)
Gán 4 nội dung thật vào 4 tầng chữ (đúng khoảng line-height cho phép):
1. Tổng thanh toán đơn hàng (123.000đ) -> Tầng H1 (32px) | Line-height: 32 x 1,25 = 40px (trong khoảng 1,2 - 1,35).
2. Tên quán ăn / Đơn vị bán (Cơm Gà Xối Mỡ 142) -> Tầng H2 (24px) | Line-height: 24 x 1,25 = 30px (trong khoảng 1,2 - 1,35).
3. Dòng phí & món ăn (Tạm tính: 116.000đ / Phí giao hàng: 7.000đ) -> Tầng Body (16px) | Line-height: 16 x 1,5 = 24px (trong khoảng 1,4 - 1,6).
4. Mã đơn hàng & Thời gian đặt (#SF-201908 • 12:15) -> Tầng Caption (12px - Monospace) | Line-height: 12 x 1,5 = 18px (trong khoảng 1,4 - 1,6).

Mình đã áp dụng ở đâu:
- Mình áp dụng hệ thống phân cấp 4 tầng chữ này cho màn hình Chi tiết hóa đơn đơn hàng trên ứng dụng đặt đồ ăn quen thuộc hằng ngày (hiển thị tổng tiền thanh toán, tên quán, các dòng phí và mã đơn hàng).
- Các khoản tiền đều được căn lề phải thẳng hàng với tên khoản mục bên trái, giữ đúng tỷ lệ line-height chuẩn và không sao chép logo hay hình ảnh có bản quyền.

```

---

### PHẦN 2: KHU VỰC DESIGN (Dán ghi chú thông số vào Section `Design` trên FigJam)

#### 1. Hướng dẫn dựng nhanh 2 khung màn hình trên FigJam

1. **Chia 2 Section:** Tạo 2 khung `Section` đặt cạnh nhau: **Design** (bên trái) và **Report** (bên phải). Đặt tên file: `[Tên Lớp]_IT103_Session02_Ex08`.
2. **Dựng khung Hóa đơn chuyến đi (`375 x 812 px`):**
* Vẽ khung hình chữ nhật nền trắng `#FFFFFF`, viền xám nhạt `#E2E8F0`, kích thước `375 x 812 px`.
* **Kẻ lưới (Grid):** Đặt 4 dải hình chữ nhật dọc mờ (opacity `10%`), lề trái/phải `16 px`, khoảng cách rãnh giữa các cột `12 px`.
* **Sắp xếp 8 nội dung bắt buộc (từ trên xuống dưới):**
* **Tổng thanh toán (`68.400đ`):** Đặt nổi bật nhất ở phần đầu thẻ hóa đơn (`H1 32px`, `Bold`, màu `#2563EB` hoặc `#0F172A`).
* **Thông tin tài xế & xe:** Tên tài xế `Lê Quang Minh` (`H2 24px`, `Bold`) đi kèm biển số `30K-108.01` (`H3 20px`, font **Monospace**) và mã chuyến `GR-20108K` (`Caption 12px`, font **Monospace**).
* **Lộ trình (`85 Hàng Nón đến Sân bay Nội Bài`):** Cỡ `H3 20px`, hiển thị gọn tối đa **2 dòng** (nếu dài hơn dùng dấu `...`).
* **Bảng chi tiết dòng tiền (căn lề 2 bên chuẩn quy tắc):**
* Hàng 1 (1 dòng): Bên trái ghi `Cước 12 km` — Bên phải gióng thẳng lề ghi `57.000đ` (`Body 16px`).
* Hàng 2 (1 dòng): Bên trái ghi `Phụ phí giờ cao điểm x1.2` — Bên phải gióng thẳng lề ghi `+11.400đ` (`Body 16px`).
* Hàng 3 (1 dòng): Bên trái ghi `Tổng thanh toán` — Bên phải gióng thẳng lề ghi `68.400đ` (`Body 16px` nhãn / `H1 32px` số tiền).


* **Ghi chú cuối hóa đơn (`Hóa đơn điện tử đã gửi về email của bạn`):** Cỡ `Caption 12px`, tối đa **2 dòng**.




3. **Dựng khung màn hình ứng dụng của bạn (Bước 4 - `375 x 812 px`):** Đặt bên cạnh khung hóa đơn chuyến đi, thể hiện đủ 4 nội dung thật ở Bước 4 với các dòng tiền căn lề phải thẳng hàng.

#### 2. Ghi chú thông số kỹ thuật đặt cạnh các phần tử (Bấm Copy dán vào Sticky Note bên cạnh khung Design)

```text
THÔNG SỐ KỸ THUẬT TYPOGRAPHY & LAYOUT (DÙNG ĐỂ CHẤM ĐIỂM)
- Khung màn hình: 375 x 812 px | Lưới Grid: 4 cột, lề (Margin) 16 px, rãnh (Gutter) 12 px.
- Họ font sử dụng (tối đa 2 font chính + 1 Monospace, hỗ trợ đủ dấu tiếng Việt):
  1. Font chính 1 (Tiêu đề H1, H2, H3): Inter
  2. Font chính 2 (Nội dung Body, Caption): Roboto
  3. Font định danh (Biển số, Mã chuyến): JetBrains Mono (Monospace)

- Chi tiết thông số 5 tầng chữ:
  + Tầng H1 ("68.400đ"): Font Inter | Cỡ 32px | Bold (700) | Line-height: 40px | Màu #2563EB (nổi bật nhất).
  + Tầng H2 ("Lê Quang Minh"): Font Inter | Cỡ 24px | Bold (700) | Line-height: 30px | Màu #0F172A.
  + Tầng H3 Lộ trình ("85 Hàng Nón đến Sân bay Nội Bài"): Font Inter | Cỡ 20px | SemiBold (600) | Line-height: 26px | Màu #1E293B (tối đa 2 dòng).
  + Tầng H3 Biển số ("30K-108.01"): Font JetBrains Mono | Cỡ 20px | Bold (700) | Line-height: 26px | Màu #0F172A.
  + Tầng Body Khoản mục ("Cước 12 km: 57.000đ", "Phụ phí giờ cao điểm x1.2: +11.400đ"): Font Roboto | Cỡ 16px | Regular (400) / Medium (500) | Line-height: 24px | Màu #334155 (tên căn trái, số tiền gióng thẳng lề phải trên 1 dòng).
  + Tầng Caption Mã chuyến ("GR-20108K"): Font JetBrains Mono | Cỡ 12px | SemiBold (600) | Line-height: 18px | Màu #475569.
  + Tầng Caption Ghi chú ("Hóa đơn điện tử đã gửi về email của bạn"): Font Roboto | Cỡ 12px | Regular (400) | Line-height: 18px | Màu #64748B (tối đa 2 dòng).

```

---

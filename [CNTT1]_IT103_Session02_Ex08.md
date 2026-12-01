Dưới đây là toàn bộ nội dung bài làm **`[Tên Lớp]_IT103_Session02_Ex08`** (*Thiết kế hệ thống chữ cho màn hình hóa đơn chuyến đi*), được trình bày rõ ràng theo đúng hai khu vực **Report** và **Design** trong các khung mã nguồn có nút **Copy** để bạn sao chép nhanh và dán thẳng lên bảng **FigJam**.

---

### PHẦN 1: KHU VỰC REPORT (Dán vào Section `Report` trên FigJam)

```text
========================================================================
KHU VỰC REPORT — [CNTT1]_IT103_Session02_Ex08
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

(Phép tính cước: 57.000đ x 1,2 = 68.400đ; phụ phí giờ cao điểm là +11.400đ).

------------------------------------------------------------------------
BƯỚC 3: KIỂM TRA MÃ ĐỊNH DANH & ĐẾM KÝ TỰ DỄ NHẦM (GR-20108K)
- Số ký tự dễ nhầm (0, O, 1, I) trong mã chuyến "GR-20108K": Có tổng cộng 3 ký tự dễ nhầm, gồm:
  + Hai chữ số "0" (tại vị trí thứ 4 và thứ 6).
  + Một chữ số "1" (tại vị trí thứ 5).
  + Không có chữ cái "O" và "I" in hoa.
- Nhận xét sau khi phóng to và dùng font Monospace (JetBrains Mono / Roboto Mono): Các ký tự đều nhau về chiều ngang, số "0" có điểm đánh dấu phân biệt rõ với chữ "O", số "1" rõ nét không lẫn với chữ "I" hay "l", giúp Quỳnh đối chiếu mã chuyến và biển số 30K-108.01 với tin nhắn chính xác ngay từ lần đầu.

------------------------------------------------------------------------
BƯỚC 4: THỬ NGHIỆM VỚI ỨNG DỤNG CỦA BẠN — MÀN HÌNH "CHI TIẾT ĐƠN HÀNG" (ĐẶT ĐỒ ĂN)
Gán ít nhất 4 nội dung thật vào 4 tầng chữ (line-height nằm trong khoảng cho phép):
1. Tổng thanh toán đơn hàng (123.000đ) -> Tầng H1 (32px) | Line-height: 32 x 1,25 = 40px (hệ số 1,25).
2. Tên quán ăn (Cơm Gà Xối Mỡ 142) -> Tầng H2 (24px) | Line-height: 24 x 1,25 = 30px (hệ số 1,25).
3. Dòng phí & tiền món (Tiền món: 116.000đ / Giảm phí giao hàng: -15.000đ) -> Tầng Body (16px) | Line-height: 16 x 1,5 = 24px (hệ số 1,5).
4. Mã đơn hàng (#SF-201908) -> Tầng Caption (12px - Font Monospace) | Line-height: 12 x 1,5 = 18px (hệ số 1,5).

Mình đã áp dụng ở đâu:
- Mình áp dụng hệ thống chữ 4 tầng này cho màn hình Chi tiết hóa đơn đơn hàng trên ứng dụng đặt đồ ăn quen thuộc hằng ngày (hiển thị tổng thanh toán, tên quán, các dòng phí và mã đơn hàng).
- Tên các khoản mục được căn lề trái, số tiền căn thẳng lề phải trên cùng một dòng ngang, giữ đúng khoảng line-height chuẩn và không dùng logo hay hình ảnh có bản quyền.

```

---

### PHẦN 2: KHU VỰC DESIGN (Dán ghi chú thông số vào Section `Design` trên FigJam)

```text
========================================================================
THÔNG SỐ KỸ THUẬT DESIGN — [Tên Lớp]_IT103_Session02_Ex08
========================================================================

- Khung màn hình: 2 khung hình chữ nhật kích thước 375 x 812 px đặt cạnh nhau (1 khung Hóa đơn chuyến đi cho Quỳnh, 1 khung Chi tiết đơn hàng ứng dụng cá nhân ở Bước 4).
- Lưới (Grid): 4 cột dựng bằng các dải hình chữ nhật mờ (opacity 10%), lề trái/phải 16 px, rãnh (gutter) 12 px.
- Họ font sử dụng (tối đa 2 font chính + 1 Monospace, không dùng Serif/Display cho dữ liệu, hỗ trợ đủ dấu tiếng Việt và dễ đọc ở cỡ 12px):
  + Font chính 1: Inter (dùng cho H1, H2, H3)
  + Font chính 2: Roboto (dùng cho Body, Caption)
  + Font định danh (Monospace): JetBrains Mono (dùng cho biển số 30K-108.01 và mã chuyến GR-20108K)

- Quy tắc gióng hàng & độ dài chữ:
  + Tổng thanh toán 68.400đ hiển thị nổi bật nhất (H1 32px, Bold, màu nhấn #2563EB).
  + Các dòng khoản mục (Cước 12 km: 57.000đ; Phụ phí giờ cao điểm x1.2: +11.400đ; Tổng thanh toán: 68.400đ): mỗi dòng chỉ 1 dòng, tên khoản mục căn lề trái, số tiền gióng thẳng lề phải trên cùng một hàng ngang.
  + Lộ trình ("85 Hàng Nón đến Sân bay Nội Bài") và Ghi chú ("Hóa đơn điện tử đã gửi về email của bạn"): tối đa 2 dòng, nếu vượt quá sẽ cắt bằng dấu "...".

- Thông số từng phần tử cần chấm (ghi chú cạnh khối):
  + Tổng 68.400đ: Font Inter | 32px | Bold (700) | Line-height: 40px | Màu #2563EB (nền #FFFFFF).
  + Tên tài xế "Lê Quang Minh": Font Inter | 24px | Bold (700) | Line-height: 30px | Màu #0F172A (nền #FFFFFF).
  + Lộ trình "85 Hàng Nón đến Sân bay Nội Bài": Font Inter | 20px | SemiBold (600) | Line-height: 26px | Màu #1E293B (nền #FFFFFF, tối đa 2 dòng).
  + Biển số "30K-108.01": Font JetBrains Mono | 20px | Bold (700) | Line-height: 26px | Màu #0F172A (nền #F1F5F9).
  + Dòng cước & Phụ phí: Font Roboto | 16px | Regular (400) / Medium (500) | Line-height: 24px | Màu #334155 (nền #FFFFFF).
  + Mã chuyến "GR-20108K": Font JetBrains Mono | 12px | SemiBold (600) | Line-height: 18px | Màu #475569 (nền #F8FAFC).
  + Ghi chú "Hóa đơn điện tử đã gửi về email của bạn": Font Roboto | 12px | Regular (400) | Line-height: 18px | Màu #64748B (nền #FFFFFF, tối đa 2 dòng).

```

---

# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Trần Bảo Trân
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/WtM3BFKzclGg

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [ x] Ảnh co giãn
- [ x] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [ x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [ ] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |font-size: 1.75 rem; | Mọi bề rộng: cỡ chữ .section-title không đổi về 1.75rem| Đổi thành font-size: 1.75rem;|
| 2 |display: #555555; |Mọi bề rộng: #bac-si .btn mất display: inline-block; nên nút không giữ đúng hộp/nền nút |Đổi thành color: #555555; hoặc xóa quy tắc |
| 3 |text-decoration: none; trên body | Mọi bề rộng: khai báo thừa, không gây lỗi hiển thị riêng| Xóa dòng này khỏi body|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1| 351| không|
| 768px | 3| 214| không|
| 1280px | 3| 353|không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)

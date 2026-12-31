# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:** Pham Thu Huyen
- **Lớp:** CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/0V30Z6WRfXhl

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |2-5|Ở mọi bề rộng (từ `320px` đến `1400px`), toàn bộ ảnh trên trang bị ép chiều cao cứng `300px` và kéo rộng `100%` khung chứa, khiến ảnh bị biến dạng/méo tỉ lệ (ảnh nhỏ bị phóng to vỡ nét, ảnh dọc/ngang bị bóp méo). |height: auto; |
| 2 |dòng 15 |Ở bề rộng từ `1024px` trở lên (ví dụ `1280px`), cả hai điều kiện đều đúng nên quy tắc `.card { flex-basis: 48%; }` (dòng 31) nằm sau sẽ ghi đè lên quy tắc `1024px` (dòng 17). Kết quả là trên màn hình desktop (`>= 1024px`), mỗi hàng chỉ hiển thị **2 thẻ** thay vì **3 thẻ** như yêu cầu. | Đưa toàn bộ khối @media (min-width: 768px) lên trước `@media (min-width: 1024px)`. |
| 3 |dòng 17 |Ở bề rộng từ `1024px` trở lên (khi đã sửa thứ tự media query), vì `.card-list` có `gap: 1rem`, tổng chiều rộng `3 * 33.33% = 99.99%` cộng thêm `2rem` khoảng cách giữa các thẻ sẽ **vượt quá 100%** khung chứa. Điều này khiến thẻ thứ 3 bị rớt xuống hàng dưới, chỉ còn **2 thẻ trên mỗi hàng** thay vì 3 thẻ. |Đổi `flex-basis: 33.33%;` thành `flex-basis: 31%;` đúng theo yêu cầu Mục 4.7. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1|358px |Không |
| 768px |2|353px |Không |
| 1280px |3|387px |Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch so với yêu cầu ở Mục 4.7. Ở cả 3 mốc 390px, 768px và 1280px, số thẻ trên hàng đầu lần lượt là 1, 2 và 3 thẻ, trang không xuất hiện thanh cuộn ngang.

# Thiết kế trang chợ phiên làng gốm Đất Nung (bản 2)

## Ý tưởng

Trang là bảng thông báo của ban quản lý chợ, đọc trên điện thoại khi đi chợ. Bản này chuyển sang tông xanh ngọc và xanh sage, nhẹ như men xanh trên sứ trắng. Tiêu đề dùng serif có dấu tiếng Việt đầy đủ. Điểm nhấn là dải viền xanh ngọc bên trái mỗi gian hàng, vì mỗi gian là một lò khác nhau. Giá tiền in màu gạch nung để nổi bật trên nền xanh nhạt.

## Bảng màu

| Vai trò | Tên | HEX | Tương phản ước tính (WCAG) |
|---|---|---|---|
| Nền trang | Men trắng sage | #FAFAF9| nền chuẩn |
| Chữ chính, chữ trong gian hàng | Đen xanh rêu | #1E2A24 | khoảng 14 : 1 trên nền trang; khoảng 11,8 : 1 trên thẻ gian hàng |
| Tiêu đề, viền gian hàng, viền chân trang, nền thanh trên | Xanh ngọc | #2F6B4F | khoảng 5,8 : 1 trên nền trang; khoảng 5,2 : 1 trên thẻ gian hàng |
| Giá tiền, liên kết trong bài | Gạch nung | #8C3A2B | khoảng 7,0 : 1 trên nền trang; khoảng 6,3 : 1 trên thẻ gian hàng |
| Nền thẻ gian hàng | Sage nhạt | #E2EBE3 | nền |

Chữ trên thanh trên (#F4F7F2 trên #2F6B4F): khoảng 5,8 : 1.

Tỷ lệ tính tay từ mã HEX theo công thức WCAG, chưa đo bằng trình duyệt. Mục tự kiểm bên dưới ghi việc cần đo lại.

## Bảng chữ

| Phần tử | Họ phông | Độ đậm | Cỡ |
|---|---|---|---|
| Tiêu đề h1 | Noto Serif (dự phòng Georgia, serif) | 600 | 2,5 rem từ 40 rem trở lên, 1,9 rem trên điện thoại |
| Tiêu đề h2, h3, tên thương hiệu | Noto Serif (dự phòng Georgia, serif) | 600 | h2 1,6 rem; h3 1,25 rem; thương hiệu 1,25 rem |
| Chữ thân bài, danh sách, chân trang | Be Vietnam Pro (dự phòng system-ui, sans-serif) | 400 | 1,0625 rem, dãn dòng 1,6 |
| Giá tiền, liên kết, tên thanh trên | Be Vietnam Pro | 600 | 1,0625 rem (giá); 1 rem (liên kết thanh trên) |
| Đoạn dẫn đầu trang | Be Vietnam Pro | 400 | 1,125 rem |

Hai họ, mỗi họ có chữ tiếng Việt. Serif dành cho tiêu đề, sans cho chữ đọc.

## Bảng quy tắc CSS

| Bộ chọn | Loại | Phần tử khớp |
|---|---|---|
| `.site-header` | lớp vai trò | thanh trên cùng |
| `.site-nav` | lớp vai trò | menu ba mục |
| `.stall` | lớp vai trò | ba thẻ gian hàng |
| `.price` | lớp vai trò | giá tiền trong từng gian |
| `.schedule`, `.route`, `.map-link`, `.site-footer`, `.lead`, `.brand` | lớp vai trò | các khối còn lại |
| `.site-nav a, .map-link` | nhóm bộ chọn | liên kết menu và liên kết sơ đồ (dùng chung đậm và gạch chân) |
| `.stall .price` | hậu duệ | giá tiền trong thẻ gian hàng |
| `.site-header .site-nav a` | hậu duệ | liên kết trên thanh trên (màu sáng, viền focus nhạt) |
| `main a:focus-visible` | pseudo-class | liên kết trong bài khi bàn phím chọn |

Không dùng id, `!important` hay thuộc tính `style` nội tuyến. HTML chỉ thêm `class`, nội dung giữ nguyên.

## Liên kết và focus

Mọi liên kết có gạch chân dày 2 px và màu khác chữ thường. Khi dùng bàn phím, liên kết có viền xanh ngọc rõ. Trên thanh trên, viền đổi sang sage nhạt để thấy trên nền xanh.

## Bảng tự kiểm

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Tương phản mọi cặp chữ/nền ≥ 4,5 : 1 | Lighthouse (Accessibility) hoặc WCAG Contrast Checker | Chưa đo |
| Mọi họ phông có tệp phông và dự phòng; dấu tiếng Việt đúng vị trí | DevTools > Network, lọc Font; DevTools > Rendered Fonts | Chưa đo |
| Bố cục không tràn ngang ở 390 px | DevTools > Device toolbar, chọn 390 px | Chưa đo |
| Liên kết nhận ra được và có focus khi bấm Tab | Bấm Tab qua trang, chụp viền focus | Chưa đo |
| Không có lỗi CSS hay HTML | Trình kiểm CSS và HTML của W3C | Chưa đo |

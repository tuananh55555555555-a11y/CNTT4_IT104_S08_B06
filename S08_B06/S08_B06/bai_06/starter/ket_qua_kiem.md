# Phiếu kết quả kiểm

Họ tên: Trần Tuấn Anh  
Lớp: CNTT4  
Trình duyệt và phiên bản: Chưa ghi nhận phiên bản trình duyệt.

| Việc kiểm | Kết quả |
|---|---|
| `python kiem_tra.py 6` (số mục đạt) | Chưa chạy trực tiếp script trong môi trường kiểm thử. |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm được trên W3C Nu. |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm được trên CSS Jigsaw. |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Theo CSS: bề rộng 336 px; đệm 20 px mỗi cạnh; viền 1 px mỗi cạnh. Bề rộng phần nội dung bên trong là 294 px. |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Theo phép tính từ CSS: bề rộng ngoài thành 378 px (336 + 40 px đệm + 2 px viền), vượt vùng nội dung chính 351 px; có thể gây cuộn ngang. Chưa xác nhận bằng thao tác trình duyệt. |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | 12 px từ mép trong phía trên và 12 px từ mép trong phía phải (theo `top: 0.75rem`, `right: 0.75rem`). |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Khi không còn thẻ làm phần tử định vị, nhãn absolute sẽ định vị theo khung chứa định vị gần nhất; nếu không có phần tử nào như vậy thì theo khung nhìn ban đầu của trang. Chưa xác nhận vị trí thực tế bằng DevTools. |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | CSS đặt `position: sticky`, `top: 0`, `z-index: 10` và nền trắng; theo cấu hình, header bám mép trên và nằm trên các thẻ. Chưa kiểm tra thao tác cuộn trực tiếp. |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Theo bản bàn giao thiết kế: trắng trên đỏ son 6,57:1; đỏ son trên trắng 6,57:1. Chưa đo lại bằng DevTools. |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Theo khai báo CSS: tên đèn dùng Quicksand; câu mô tả dùng Noto Sans. Chưa xác nhận mục Rendered Fonts sau khi tải phông. |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Theo kích thước CSS hiện tại (đang bật `box-sizing: border-box`): thẻ rộng 336 px, nằm trong vùng nội dung 90%; không dự kiến có cuộn ngang ở 390 px hoặc 1280 px. Chưa xác nhận trực tiếp trên trình duyệt. |

## Ghi chú

Các số đo hình hộp và khoảng cách nhãn ở trên được tính từ quy tắc CSS và bản bàn giao thiết kế. Những mục yêu cầu thao tác trình duyệt, kiểm tra trực tuyến hoặc chạy script được đánh dấu chưa kiểm/chưa xác nhận; cần thực hiện trực tiếp trước khi nộp để thay bằng kết quả quan sát thực tế.

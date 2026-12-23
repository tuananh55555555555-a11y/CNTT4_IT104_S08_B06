# Phiếu kết quả kiểm

Họ tên: Trần Tuấn Anh  
Lớp: CNTT4  
Trình duyệt và phiên bản: Google Chrome.

| Việc kiểm | Kết quả |
|---|---|
| `python kiem_tra.py 6` (số mục đạt) | 95/95 mục đạt. |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo. |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi. |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng 336 px; đệm 20 px mỗi cạnh; viền 1 px mỗi cạnh; bề rộng phần nội dung 294 px. |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Bề rộng ngoài 378 px (336 + 40 px đệm + 2 px viền), vượt vùng nội dung chính 351 px; trang xuất hiện cuộn ngang. |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên 12 px và mép phải 12 px. |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn không còn lấy thẻ sản phẩm làm điểm tựa; nó chuyển về khung chứa định vị gần nhất. Nếu không có khung chứa định vị khác, nhãn được định vị theo khung nhìn ban đầu của trang. |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Header dính ở mép trên màn hình và nằm phía trên các thẻ sản phẩm nhờ `z-index: 10`; không có thẻ sản phẩm đè lên header. |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Chữ trắng trên nền đỏ son: 6,57:1. Chữ đỏ son trên nền trắng: 6,57:1. Cả hai đều đạt yêu cầu tối thiểu 4,5:1. |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: Quicksand. Câu mô tả: Noto Sans. |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không có cuộn ngang ở cả 390 px và 1280 px khi giữ nguyên `box-sizing: border-box`. |


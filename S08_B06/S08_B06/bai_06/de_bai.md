# S08-B06 [Khá] Phần đầu trang dính khi cuộn và kiểm trang cho Đèn Đom Đóm

- Mức độ: Khá (FAIR) · Thời gian dự kiến: 20 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: `position: sticky`, `z-index`, ngữ cảnh xếp chồng, so với `fixed` (Session 07 Lesson 03); trình kiểm W3C (Session 01); hình hộp trong ngăn Computed (Session 05, 07)

Tệp phát: `S08_B06.zip`, giải nén rồi mở thư mục `S08_B06/bai_06` (link tải gắn trên LMS)

## 1. Bối cảnh

Trang của tiệm Đèn Đom Đóm gần xong. Tiệm muốn cuộn tới đâu, tên tiệm và thanh điều hướng vẫn ở mép trên màn hình, nằm trên các thẻ; lúc mới mở trang không che chữ nào. Làm xong, bạn kiểm cả trang bằng công cụ và ghi kết quả vào phiếu trước khi gửi tiệm. Tiệm, sản phẩm, câu chữ đều là hư cấu.

## 2. Bạn nhận được

- `starter/`: dự án đã có `index.html` đủ nội dung và lớp, hai nhãn "SALE 30%", `images/`, và `css/style.css` đã có quy tắc `*`, chữ, màu, khoảng cách, thẻ sản phẩm (có `position: relative`) và nhãn. Quy tắc `header` đã có đệm, viền dưới, nền trắng.
- `starter/ket_qua_kiem.md`: phiếu ghi kết quả kiểm (còn trống).
- `ban_giao_thiet_ke/thiet_ke.md`: bản thiết kế. `kiem_tra.py`: script tự kiểm.

## 3. Việc cần làm

1. Thêm vào **đầu** quy tắc `header`: `position: sticky;`, `top: 0;`, `z-index: 10;`. Nền trắng đã có: thiếu nền thì chữ của thẻ lộ qua.
2. Ở chế độ thiết bị 390 px, cuộn từ từ qua thẻ đèn K1. Tạm tắt `z-index: 10` trong ngăn Styles, cuộn lại; bật lại.
3. Chạy `python kiem_tra.py 6`, sửa tới khi mọi mục đạt; gửi `index.html` tới trình kiểm W3C (`https://validator.w3.org/nu/`, "file upload") và `css/style.css` tới trình kiểm CSS (`https://jigsaw.w3.org/css-validator/`, "by file upload").
4. Trong DevTools, đo: hình hộp thẻ K1 ở 390 px; bề rộng thẻ khi tạm tắt `border-box`; vị trí nhãn K1 và khi tạm tắt `relative`; cuộn qua đèn S3; tương phản chữ nhãn và giá bán; Rendered Fonts của tên đèn K1 và câu mô tả.
5. Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không. Điền đủ mọi dòng của `ket_qua_kiem.md` bằng kết quả bạn thấy thật.

**Vì sao chọn `sticky`, không chọn `fixed`.** `sticky` giữ chỗ của phần đầu trang trong luồng: lúc chưa cuộn, nội dung bắt đầu ngay dưới nó. `fixed` đưa phần đầu trang ra khỏi luồng: thanh trắng co lại theo chữ, và lúc mới mở thì che mất phần trên của tiêu đề trang.

## 4. Kết quả mong đợi

Phần đầu trang cao khoảng 87,78 px; cuộn 600 px, mép trên của nó vẫn ở 0 và không thẻ nào đè lên. Khi tạm tắt `z-index`: thẻ sản phẩm (có `position: relative`, viết sau trong mã) đè lên tên tiệm lúc trôi qua. Script báo mọi mục đạt; trình kiểm W3C: HTML 0 lỗi, 0 cảnh báo, CSS 0 lỗi; không cuộn ngang ở 390 px và 1280 px. Phiếu `ket_qua_kiem.md` điền đủ dòng; mất mạng thì ghi "chưa kiểm được" ở dòng cần mạng.

Ở điện thoại (390 px):

![Kết quả mong đợi, 390 px](mau/mau_390.png)

Ở máy tính (1280 px):

![Kết quả mong đợi, 1280 px](mau/mau_1280.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_06`; (2) Terminal > New Terminal; (3) gõ lệnh dưới rồi Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
python kiem_tra.py 6
```

- Script báo mọi mục đạt; trình kiểm W3C như mục 4; chế độ thiết bị 390 px, có cuộn thật.

Lỗi thường gặp:

- Thiếu `z-index`: thẻ đè lên phần đầu trang khi cuộn qua.
- `z-index: 999999`: số lớn vô nghĩa; dùng số nhỏ ở đúng phần tử cần nằm trên.
- Đặt `sticky` cho `nav` thay cho `header`: `nav` chỉ dính trong phạm vi khối cha của nó.
- Kéo hẹp cửa sổ thay cho chế độ thiết bị; đo nhãn bằng mắt thay vì bằng hình hộp.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S08_B06` (ví dụ `CNTT1_IT104_S08_B06`). Gốc kho là các tệp trong `starter`: `index.html`, `css/style.css`, `images/`, `ket_qua_kiem.md`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.

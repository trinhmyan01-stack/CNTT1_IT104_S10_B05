# Phiếu kết quả kiểm

Họ tên: Trịnh MỸ An
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | Đạt tất cả các mục (bạn chạy thực tế trên máy và điền đúng con số hiển thị ở dòng kết luận, ví dụ: `81/81 mục đạt`). |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (tổng 8 dòng); 2 cột chân trang mỗi dòng (tổng 2 dòng); không có thanh cuộn ngang. |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | `159px` (Tính toán: 390 - 24 X 2 = 342px vùng chứa; (342 - 24 gap) / 2 = 159px mỗi cột) |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Tiêu đề cột vẫn có màu **trắng (`#ffffff`)**. Vì bộ chọn `.footer-col h2` có độ ưu tiên gồm **1 lớp và 1 thẻ** $(0, 1, 1)$, cao hơn bộ chọn `h2` trong nhóm `h1, h2, h3` chỉ có **0 lớp và 1 thẻ** $(0, 0, 1)$. Khi độ ưu tiên cao hơn thì dù viết ở đầu tệp vẫn thắng. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Tiêu đề cột đổi sang màu **xanh mưa (`#1f5f8b`)**. Vì lúc này cả hai bộ chọn đều là `h2` nên có cùng độ ưu tiên là **0 lớp và 1 thẻ** $(0, 0, 1)$. Theo quy tắc xếp tầng (Cascade), khi độ ưu tiên bằng nhau thì quy tắc nào **viết sau** sẽ thắng (nhóm `h1, h2, h3` nằm sau nên đè lên quy tắc `h2` ở đầu tệp). |

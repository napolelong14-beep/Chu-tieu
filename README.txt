WEB CHI TIÊU
============
Trang web quản lý thu chi cá nhân, gói trong một file (HTML/CSS/JS), không cần cài đặt.

CÁCH DÙNG
- Mở index.html bằng trình duyệt, hoặc kéo thả thư mục lên Netlify / GitHub Pages.
- Dữ liệu lưu trong localStorage của trình duyệt (không gửi đi đâu):
    chitieu-v1      các khoản chi
    chitieu-thu-v1  các khoản thu
    budget          ngân sách tháng
    theme, accent, accentHex   giao diện sáng/tối và màu chủ đạo
- Lần đầu mở có sẵn dữ liệu mẫu để xem thử. Muốn bắt đầu từ trống: giữ nút "Giữ để xoá dữ liệu" trong menu nhanh (có thể hoàn tác trong 5 giây).

TÍNH NĂNG
1. Ghi khoản chi: nhập nội dung, số tiền, danh mục (Ăn uống, Di chuyển, Học tập, Giải trí, Mua sắm), rồi trượt để lưu.
2. Ghi khoản thu: ở tab "Thu vào" (hoặc nút "Ghi một khoản thu"). Nguồn thu: Lương, Thưởng, Bán hàng, Được cho, Khác. Chọn được ngày nhận.
3. Gợi ý số tiền (cả ô chi và ô thu): nhập 5 -> 5.000 / 50.000 / 500.000; nhập 5.1 -> 5.100 / 51.000 / 510.000. Nhập số lẻ thì phải chọn một gợi ý mới ghi được. Từ 4 chữ số trở lên không hiện gợi ý.
4. Tổng chi theo kỳ Ngày / Tuần / Tháng / Năm (1, 7, 30, 365 ngày gần nhất), % thay đổi so với kỳ trước, biểu đồ đường và các số liệu nhanh (số giao dịch, trung bình mỗi ngày, khoản chi lớn nhất).
5. Biểu đồ tròn Thu / Chi: vuốt ngang (hoặc bấm Chi tiêu / Thu nhập, phím mũi tên trái phải) để đổi giữa chi theo danh mục và thu theo nguồn. Chạm một phần để ẩn hoặc hiện. Theo kỳ đang chọn.
6. Lịch tháng: mỗi ô ngày hiện thu (xanh) và chi, kèm dòng thu nhập - chi tiêu - còn lại của tháng. Ô chi tô màu theo mức (dưới 100k, dưới 1 triệu, từ 1 triệu). Chạm một ngày đã qua rồi bấm "+ Ghi khoản thu ngày này" để ghi thu cho ngày đó.
7. Ngân sách tháng: nhập số tiền để xem hạn mức an toàn mỗi ngày cho phần còn lại của tháng.
8. Các tab: Tổng quan, Giao dịch (cuộn để xem thêm, xoá có hoàn tác 5 giây), Danh mục (tỉ lệ từng danh mục), Thu vào (thu - chi - còn lại theo kỳ đang chọn, danh sách khoản thu, xoá có hoàn tác).
9. Lọc theo danh mục chi bằng menu ở đầu trang.
10. Tìm kiếm và bảng lệnh: nút ⌘K / Ctrl K. Tìm cả khoản chi lẫn khoản thu, có lệnh thêm khoản chi / thu, xem tab, xem biểu đồ thu / chi, sao chép CSV, xoá bộ lọc tìm kiếm.
11. Menu nhanh: Ghi một khoản chi, Ghi một khoản thu, Xem thống kê, Xem từng khoản, Xoá khoản vừa ghi, Giữ để xoá dữ liệu (xoá cả thu và chi).
12. Sao chép CSV: gồm cả thu và chi, cột Loại / Ngày / Nội dung / Danh mục / Số tiền. Ô bắt đầu bằng = + - @ được thêm dấu ' phía trước để Excel không hiểu là công thức.
13. Thông báo xếp chồng (tối đa 3): rê chuột để xoè ra, vuốt ngang để tắt, có nút Hoàn tác khi ghi hoặc xoá.
14. Giao diện: sáng / tối, đổi màu chủ đạo (bảng màu hoặc chọn tuỳ ý), cặp phông chữ và tỉ lệ cỡ chữ (có nút sao chép CSS). Tôn trọng chế độ giảm chuyển động của hệ thống.
15. Chân trang: liên kết nhanh tới các phần và chức năng chính.

- Giờ ghi: thông báo xác nhận khi ghi chi / thu hiện giờ (ví dụ "Đã ghi 30.000₫ cho Ăn uống lúc 21:22"; thu ghi cho ngày khác hiện thêm "ngày 10/12"). Danh sách giao dịch và danh sách thu cũng hiện giờ. Khoản thu cũ lưu lúc đúng 12:00 (giờ mặc định trước đây) thì không hiện giờ.

GHI CHÚ PHIÊN BẢN
- Bản gộp lấy "so-chi-tieu-icon-fixed" làm nền: bảng lệnh 046, gợi ý số tiền, cặp phông 303, xoá có hoàn tác 470, footer 418, icon danh mục đã sửa. Đã bỏ các phần trùng của bản cũ (ô tìm kiếm 429, nút giữ-để-xoá nhỏ ở từng dòng).
- Bản này: thêm biểu đồ tròn thu nhập vuốt ngang cùng biểu đồ chi; gợi ý số tiền cho ô thu; tab Thu vào, bảng lệnh, menu nhanh và CSV đều gồm cả khoản thu; chân trang cùng khung với các thẻ.
- Đã sửa: số liệu theo kỳ tự cập nhật khi để trang mở lâu; lịch chỉ vẽ lại một lần mỗi lần cập nhật; nút Giữ để xoá hiện cả khi chỉ có khoản thu; ô vuông thừa ở nút menu nhanh sau khi chạm; chặn công thức độc hại trong CSV.
- Tối ưu: vòng lặp con trỏ chỉ chạy khi di chuột; bỏ CSS và mã dot grid không dùng.

GIẤY PHÉP
Các thành phần giao diện: MIT (c) 2026 Seokwoooo, https://lucianlabs.dev/uxui-prompt

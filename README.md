# Theo dõi đào tạo · Training Tracker

Thả file Excel danh sách nhân viên vào, thấy ngay ai đã học, ai chưa học, còn thiếu khoá nào.

**[▶ Mở dùng ngay](https://hoangdaohuy.github.io/Training-Tracker/)** · **[⬇ Tải file HTML](https://github.com/hoangdaohuy/Training-Tracker/releases/latest/download/Training-Tracker.html)** (bấm đúp, mở bằng Chrome, không cần mạng)

![Giao diện với số liệu giả](anh/giao-dien.png)

## Làm được gì
- Đếm tổng nhân viên, đã học, chưa học, tỉ lệ. Mỗi người học nhiều khoá vẫn đếm đúng theo người.
- Biểu đồ theo bộ phận hoặc theo khoá học. Bấm vào một dòng để lọc.
- Danh sách từng người: đã xong mấy khoá, còn thiếu khoá nào. Xuất ra Excel để nhắc học.
- Lọc theo bộ phận, khoá học, nhóm học, công việc. Tìm tên không cần gõ dấu.
- In hoặc lưu PDF.
- Lưu trang cho bộ phận xem: một file HTML có sẵn số liệu, người khác mở là thấy, không cần thả file.

## File Excel cần có gì
Một trong hai kiểu, tên cột tiếng Việt hoặc tiếng Anh:

| Kiểu | Ví dụ |
|---|---|
| Mỗi dòng một khoá | Mã NV, Họ tên, Bộ phận, Khoá học, Trạng thái, Ngày học, Ngày hết hạn (nếu có) |
| Mỗi khoá một cột | Mã NV, Họ tên, Bộ phận, 5S, An toàn, PCCC (đánh x hoặc ghi ngày) |

Nên có cột mã nhân viên, để hai người trùng tên không bị tính là một. Trong trang có nút **Tải file mẫu**. Nhận .xlsx, .xls, .xlsm, .csv. Trang đoán sai cột hay trạng thái thì mở "Cách đọc file" ở cuối trang để đổi.

## Cách đếm
- Một người là **đã học** khi xong hết các khoá đang lọc. Còn thiếu một khoá là **chưa học**.
- Học lại cùng một khoá: có một lần đạt là tính xong.
- Có cột **Ngày hết hạn** (chứng nhận an toàn, tay nghề): quá hạn thì tính là chưa học và ghi rõ "hết hạn". Hết hạn đúng hôm nay vẫn còn tính.
- Ô trống tính là chưa học. Nếu ô trống nghĩa là không cần học, đổi sang "Không tính".
- Ghi N/A, Miễn, Không cần thì không tính khoá đó cho người đó.

## Cho bộ phận bấm link là xem được (SharePoint)
1. Thả file Excel vào, lọc theo bộ phận nếu chỉ muốn gửi phần của bộ phận đó, bấm **Lưu trang cho bộ phận xem**.
2. Trên SharePoint, vào **Site Pages** → **Create or upload** → **Upload HTML page**, chọn file vừa lưu, mở ra và bấm **Publish**.
3. Bấm **Share**, chọn đúng người được xem, gửi link.

Số liệu là của ngày bấm lưu (ghi ở đầu trang). Excel đổi thì lưu và tải lên lại. Chứng nhận hết hạn thì trang tự tính theo ngày người xem mở. File này **có tên và mã nhân viên**, chỉ để ở nơi nội bộ.

Mục Upload HTML page là tính năng mới của Microsoft ([hướng dẫn](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages)), có thể công ty bạn chưa có. Tác giả chưa thử trên SharePoint thật, mới thử trong khung cách ly tương tự.

## Dữ liệu nhân viên
File được đọc ngay trong trình duyệt trên máy bạn. Trang không gửi dữ liệu đi đâu, không lưu lại, và được khai báo để trình duyệt chặn kết nối mạng (Content-Security-Policy). Đóng trang là hết. Riêng file do nút **Lưu trang cho bộ phận xem** tạo ra thì có chứa dữ liệu.

## Nói trước
Bản 1.2.2, miễn phí, không phải mã nguồn mở (xem [LICENSE](LICENSE)). Chưa đọc được bảng có tên khoá gộp ô trên hai dòng tiêu đề. Bảng mỗi khoá một cột thì chưa xét ngày hết hạn. Hãy đối chiếu vài người với file gốc trước khi báo cáo. Lỗi hoặc góp ý: bấm **💬 Góp ý** ở đầu trang để gửi email, hoặc mở [Issues](https://github.com/hoangdaohuy/Training-Tracker/issues), nhớ xoá tên thật trong file gửi kèm.

Cùng tác giả: [SPC Tracker](https://github.com/hoangdaohuy/SPC-Tracker), vẽ biểu đồ và tính thống kê chất lượng.

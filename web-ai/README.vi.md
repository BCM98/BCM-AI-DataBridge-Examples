# Biến trang HTML thành đoạn văn có nguồn cho chatbot

Nếu bạn đã có bản HTML của trang chính sách, **[BCM Web-to-AI](https://apify.com/bcm98/bcm-web-ai)** sẽ loại phần điều hướng thường gặp, xuất Markdown và ghi lại URL, đoạn HTML gốc tương ứng. Công cụ không dùng mô hình AI để đoán nội dung, không tạo câu trả lời và không tự duyệt cả website.

**Xem thử không tốn phí:** mở [dữ liệu mẫu](input.json), [kết quả thật khi chạy ngoại tuyến](report.json) hoặc [video minh họa](demo.mp4). Trong ví dụ giả lập, menu “Sale | Login | Wishlist” bị bỏ, còn chính sách đổi trả **14 ngày** được giữ ở `result.items[0].chunks[0].text`. Đoạn HTML liên quan nằm từ ký tự 95 tới trước ký tự 156 của trường `html`, tính từ 0.

**Khi chính sách thay đổi:** [mẫu lần hai](change-input.json) đổi từ 14 thành 30 ngày và kèm manifest của lần trước. Trong [kết quả lần hai](change-report.json), trang được đánh dấu `changed`. Ứng dụng nhận dữ liệu từ bản HTML bạn có quyền xử lý. Việc chỉ định URL trong từng mục `pages` không tự động tải trang đó.

**Muốn chạy với dữ liệu của bạn:** mở Actor, chọn đầu vào JSON, thay `url` và `html` bằng bản chụp trang được phép. Xác nhận quyền xử lý, kiểm tra phí và chỉ khi đồng ý mới chọn **Start**. Sau khi run báo **SUCCEEDED**, đọc `REPORT` và kiểm tra `status: ok` trước khi cập nhật kho tìm kiếm. Giữ lại các đoạn văn theo mã băm và manifest nếu muốn phát hiện thay đổi lần sau.

**Chi phí chạy trên Apify:** 0,0005 USD cho mỗi lần chạy thành công, cộng chi phí nền tảng Apify thực tế. Xem ví dụ đã lưu không khởi chạy app. [Mẫu và hướng dẫn tích hợp n8n, Make, MCP, API](integrations.md).

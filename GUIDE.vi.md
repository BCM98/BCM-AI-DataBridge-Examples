# Thấy giá giảm 15%, cửa hàng có nên giảm theo?

Cùng gói cà phê sen 250 g, hôm qua 100.000 đồng, hôm nay 85.000 đồng: giá giảm 15%. Nhưng nếu đó là hai quy cách đóng gói khác nhau, hoặc một bên báo theo USD, phần trăm vừa tính không còn ý nghĩa.

Đây là ví dụ giả lập, không phải dữ liệu của một cửa hàng thật. Bạn không cần chạy ứng dụng để theo dõi phép tính.

**Bước 1. Kiểm tra hai giá có so được không.** Đối chiếu cùng SKU, cùng phiên bản và đơn vị bán, cùng tiền tệ, cùng điều kiện chào bán. Nếu thiếu giá trước đó hoặc không ghép được đúng mặt hàng, giữ lại để kiểm tra; đừng phát cảnh báo giảm giá.

**Bước 2. Tính phần trăm và giữ nguồn đối chiếu.** (85.000 − 100.000) ÷ 100.000 = −15%. Giữ cả hai nguồn bên cạnh kết quả. Trong [BCM Product Offer trên Apify](https://apify.com/bcm98/bcm-product-offer), dữ liệu cũ nằm ở `baseline_pages`, dữ liệu mới ở `pages`. Chỉ nhập dữ liệu bạn có quyền sử dụng, không cần gửi đơn hàng hay thông tin khách.

**Bước 3. Kiểm tra giá sàn của chính cửa hàng.** Giả sử giá vốn 70.000 đồng, phí cố định 1.000 đồng, phí bán hàng 5% doanh thu và bạn cần giữ 15% doanh thu sau các chi phí vừa khai. Sàn là (70.000 + 1.000) ÷ (1 − 5% − 15%) = 88.750 đồng. Với bước giá 1.000 đồng, phải làm tròn **lên 89.000 đồng**. Như vậy giảm xuống đúng 85.000 đồng sẽ không đạt mục tiêu. Đây là ước tính phần còn lại theo dữ liệu mẫu, chưa tính thuế, hoàn trả hay mọi chi phí vận hành.

**Chọn công cụ theo dữ liệu đang có**

| Nếu bạn có… | Dùng thử tài liệu của… | Phí BCM / lần chạy thành công |
| --- | --- | ---: |
| HTML có quyền sử dụng | [Web-to-AI](https://apify.com/bcm98/bcm-web-ai) chuyển thành Markdown và đoạn văn có nguồn cho chatbot | 0,0005 USD |
| Phụ đề SRT, WebVTT hay JSON | [Caption-to-AI](https://apify.com/bcm98/bcm-caption-ai) tạo đoạn có mốc thời gian; không phiên âm audio | 0,0005 USD |
| HTML và sitemap của website | [Site Index](https://apify.com/bcm98/bcm-site-index) tìm vấn đề liên kết từ dữ liệu đã cung cấp, không quét cả web | 0,001 USD |
| Hai bộ dữ liệu giá/chào bán | [Product Offer](https://apify.com/bcm98/bcm-product-offer) đối chiếu chênh lệch cùng bằng chứng; không tự đổi giá | 0,001 USD |
| Hai bộ dữ liệu quảng cáo | [Ad Compact](https://apify.com/bcm98/bcm-ad-compact) lọc trùng, tách nội dung mới, thay đổi và không còn trong lần chụp sau; không dự báo doanh thu | 0,001 USD |

Đây là công cụ do BCM98 phát triển. Xem ví dụ không khởi chạy app. Nếu chọn chạy trên Apify, ngoài phí BCM còn có phí dùng hạ tầng thực tế theo gói tài khoản của bạn.

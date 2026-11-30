---
title: "Bài viết kỹ thuật của nhóm"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này giới thiệu ba bài viết kỹ thuật của nhóm Project F. Nội dung tham khảo từ [báo cáo của Nguyễn Huy Phong](https://github.com/kazetani-SE/fcj-workshop-NguyenHuyPhong/tree/main/content/3-BlogsPosted); đường dẫn bài đăng cụ thể và phần đóng góp cá nhân của mình cần được bổ sung trước khi nộp báo cáo.

### [Blog 1 - Hành trình đưa hệ thống lên AWS: Từ HTTP, HTTPS không cần domain đến 3 cách làm Load Balancer](3.1-Blog1/)
Chia sẻ quá trình từng bước đưa hệ thống gồm Frontend và Backend lên AWS: từ bản chạy HTTP thuần với Amazon S3 và EC2, bật HTTPS không cần mua tên miền riêng bằng Amazon CloudFront (kết hợp Origin Access Control cho S3 và định tuyến `/api/*`), cho đến thử nghiệm 3 cách làm Load Balancer cho Backend (chia tải ở Frontend, tự dựng Nginx Reverse Proxy trên EC2 và giải pháp managed của AWS).

### [Blog 2 - Phân tích phương án tối ưu chi phí ECS Fargate & RDS](3.2-Blog2/)
Phân tích các bẫy chi phí phổ biến trong kiến trúc 3 tầng đa AZ trên AWS (NAT Gateway, chạy dư thừa Compute/RDS 24/7, Public IPv4 thừa và các dịch vụ tính phí cố định) và trình bày 5 chiến lược tối ưu FinOps: thay NAT Gateway bằng Security Groups 3 lớp + S3 Gateway Endpoint, co giãn ECS theo tải (`Min=1`, `Max=2`), tối ưu RDS Single-AZ với Storage Autoscaling, kiểm toán Public IPv4 và tận dụng hạn mức miễn phí của AWS.

### [Blog 3 - Upload tệp trực tiếp lên S3 bằng Pre-signed URL](3.3-Blog3/)
Giải thích cách backend kiểm tra quyền và tạo URL ký trước, trình duyệt tải tệp trực tiếp lên S3, rồi lưu metadata sau khi xác nhận kết quả. Đây là nội dung kỹ thuật của nhóm, không phải phần việc chính của Thành viên 1.

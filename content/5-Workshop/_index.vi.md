---
title: "Workshop"
weight: 5
chapter: false
pre: "<b>5. </b>"
---

# Triển khai Project F trên AWS

Project F giúp CLB F-Code quản lý nhiều mùa sự kiện, phân công ban tổ chức, theo dõi dự toán và lưu tài liệu. Trong workshop này, bạn sẽ triển khai giao diện và API dưới một tên miền, kết nối PostgreSQL riêng tư, rồi kiểm chứng luồng đăng nhập và tải tài liệu qua Amazon S3.

Đây là hướng dẫn triển khai **dự án nhóm Project F**, biên tập theo [workshop tham khảo của Nguyễn Huy Phong](https://github.com/kazetani-SE/fcj-workshop-NguyenHuyPhong/tree/main/content/5-Workshop). Phần mình phụ trách tập trung vào Backend Core, Member/Event/BTC và trục AWS Networking/Compute: VPC, Security Groups, IAM, ECR, ALB, ECS Fargate và CI/CD. RDS/giám sát và S3/CDN là phần phối hợp của các thành viên khác. Ảnh AWS trong bài là tư liệu hướng dẫn của dự án nhóm; minh chứng cá nhân cần đối chiếu với môi trường mình thực hành.

## Nội dung

1. [Tổng quan và chi phí](5.1-Workshop-overview/)
2. [Chuẩn bị](5.2-Prerequiste/)
3. [Mạng và cơ sở dữ liệu](5.3-Network-and-Database/)
4. [Triển khai Project F](5.4-Deploy-Project-F/)
5. [Kiểm chứng và demo](5.5-Validation-and-Demo/)
6. [Dọn dẹp](5.6-Cleanup/)

Dùng tài khoản và tài nguyên lab riêng để thực hành. Các kết quả trong bài là tiêu chí nghiệm thu. Chương demo hướng dẫn cách thu minh chứng từ môi trường bạn triển khai.

Cấu trúc bài tham khảo [template workshop FCAJ](https://github.com/thienluhoan/fcj-workshop-template/tree/main/content/5-Workshop).

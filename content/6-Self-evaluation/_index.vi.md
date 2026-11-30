---
title: "Tự đánh giá"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Tự đánh giá quá trình thực hiện Project F

Trong nhóm Project F, mình phụ trách **Backend Core, quản lý thành viên, chuỗi/mùa sự kiện và phân công BTC**. Ở trục AWS, mình nghiên cứu kiến trúc mạng, Security Groups, IAM và cách vận hành backend qua ECR, ALB, ECS Fargate. Phần tự đánh giá này dựa trên những thay đổi có thể đối chiếu trong [repository Project F](https://github.com/kazetani-SE/Project-F); kết quả lab AWS cá nhân cần bổ sung ảnh và cấu hình tương ứng.

| Nội dung | Kết quả có thể đối chiếu |
| --- | --- |
| Nền tảng backend | Chuẩn bị response, validation, xử lý lỗi và cấu trúc feature Member/Event. |
| Nghiệp vụ Thành viên 1 | Tích hợp Auth, Member/Event/BTC, kiểm tra quyền và xử lý lỗi tải dữ liệu sự kiện. |
| Phối hợp nhóm | Rà soát phản hồi PR và cập nhật hợp đồng dữ liệu với các phân hệ khác. |
| Hạ tầng AWS | Có tài liệu triển khai VPC, Security Groups, IAM, ECS/ALB và pipeline; cần đối chiếu ảnh cấu hình với môi trường chạy thực tế. |

## Điều mình học được

- Thiết kế ranh giới giữa xác thực, phân quyền và dữ liệu nghiệp vụ để frontend không truy cập trực tiếp database.
- Tổ chức backend theo feature, giữ DTO, mapper, repository và service dễ tìm và dễ kiểm tra.
- Đối chiếu sơ đồ AWS với cách deploy thực tế: backend của Project F hiện dùng **ECS Fargate + ALB** thay cho phương án EC2 + Nginx ban đầu.

## Điểm cần tiếp tục cải thiện

- Chạy lại kiểm thử PostgreSQL tích hợp khi Docker Engine sẵn sàng và ghi kết quả có thể tái hiện.
- Bổ sung minh chứng VPC/ALB/ECS/IAM từ AWS Console, kiểm tra trực tiếp API sau deploy.
- Đồng bộ tài liệu kiến trúc với cấu hình deployment hiện tại của nhóm.

**Mức tự đánh giá và nhận xét cá nhân:** *Cần Nguyễn Trọng Hiếu xác nhận trước khi nộp.*
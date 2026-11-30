---
title: "Event 3 - Cloud Mastery"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: Cloud Mastery

Sự kiện **Cloud Mastery** tập trung đi sâu vào kiến trúc kỹ thuật và cách đưa các hệ thống **AI Agent** lên môi trường vận hành thực tế (production) một cách có kiểm soát, an toàn và bảo mật. Nội dung buổi chia sẻ xoay quanh bộ dịch vụ **Amazon Bedrock AgentCore**, cơ chế phân quyền tại Gateway, chiến lược xây dựng ngữ cảnh (Context) và điều phối Agent có kiểm soát bằng framework **Strands**.

**Lưu ý đối chiếu:** Ngày 14/11 là thông tin Nguyễn Trọng Hiếu cung cấp cùng ảnh tham dự. Phần diễn giả và chủ đề kỹ thuật bên dưới dựa trên bài tham khảo của Phong, vốn ghi ngày 14/10; cần đối chiếu agenda của buổi 14/11 trước khi nộp.

---

### 1. Thông tin chung

| Mục | Thông tin chi tiết |
| :--- | :--- |
| **Tên sự kiện** | Cloud Mastery |
| **Ngày tổ chức** | Thứ Bảy, ngày 14/11/2026 |
| **Thời gian** | 09:00 – 17:00 (UTC+7) |
| **Địa điểm** | Tầng 26, Tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh |
| **Diễn giả** | Cần đối chiếu agenda ngày 14/11/2026 |
| **Vai trò tham gia** | Người tham dự |

---

### 2. Mục tiêu cá nhân khi tham gia

- Tìm hiểu cách kiểm soát danh tính, quyền và ngữ cảnh trong một luồng AI Agent.
- Rút ra nguyên tắc có thể áp dụng cho bảo mật backend Project F mà không nhận mình đã triển khai AgentCore.

---

### 3. Nội dung trọng tâm của sự kiện

#### 3.1. Kiến trúc các Core Services trong Amazon Bedrock AgentCore
Buổi chia sẻ hệ thống hóa các thành phần nền tảng giúp vận hành AI Agent ở quy mô doanh nghiệp mà không cần tự xây dựng hạ tầng từ đầu:
- **AgentCore Runtime:** Môi trường thực thi serverless được cách ly theo từng phiên làm việc (*session isolation* trên microVM), hỗ trợ các tác vụ chạy dài (lên tới nhiều giờ), tự động mở rộng (auto-scale) và hỗ trợ giao tiếp đa tác tử (*Agent-to-Agent / A2A*).
- **AgentCore Gateway:** Đóng vai trò cầu nối giúp chuyển đổi các API sẵn có, **AWS Lambda**, đặc tả **OpenAPI/Smithy** hoặc **MCP servers** thành các công cụ (*tools*) chuẩn hóa cho Agent, đồng thời cung cấp điểm kiểm soát truy cập tập trung và định tuyến/fallback giữa các mô hình.
- **AgentCore Memory:** Dịch vụ quản lý cả bộ nhớ ngắn hạn (ngữ cảnh trong phiên) lẫn bộ nhớ dài hạn (ghi nhớ thông tin, sở thích, bản tóm tắt và tri thức xuyên suốt nhiều phiên) mà lập trình viên không phải tự vận hành cơ sở dữ liệu riêng.
- **AgentCore Identity:** Quản lý định danh, xác thực **JWT/OAuth** và ủy quyền truy cập theo nguyên tắc đặc quyền tối thiểu (*Least Privilege*) khi Agent thay mặt người dùng thao tác trên tài nguyên AWS hoặc dịch vụ bên thứ ba.
- **AgentCore Observability:** Thu thập đầy đủ trace, log và metric cho từng bước thực thi của Agent (độ trễ suy luận, lịch sử gọi tool, chi phí và trạng thái), tích hợp trực tiếp với **OpenTelemetry**, **Amazon CloudWatch** và **AWS X-Ray**.

#### 3.2. Authorization in Bedrock AgentCore Gateway
- Khi Agent có khả năng gọi nhiều công cụ khác nhau thông qua MCP hoặc REST API, việc kiểm soát quyền truy cập ở tầng Gateway là yếu tố sống còn.
- Phiên chia sẻ làm rõ luồng xác thực đầu vào (Inbound Auth qua JWT/OAuth) kết hợp với cơ chế ủy quyền đầu ra (Outbound Auth thông qua **AgentCore Identity**), đảm bảo Agent chỉ được phép kích hoạt đúng tool và truy cập đúng phạm vi dữ liệu mà người dùng hiện tại có thẩm quyền.

#### 3.3. Building Context for Agents
- Chất lượng đầu ra của Agent phụ thuộc trực tiếp vào độ chính xác và sự gọn gàng của ngữ cảnh cung cấp cho mô hình.
- Nội dung tập trung vào cách kết hợp linh hoạt giữa ngữ cảnh phiên hiện tại, bộ nhớ dài hạn từ **AgentCore Memory** và tri thức truy xuất ngoài (Knowledge Bases), đồng thời tối ưu dung lượng context để tránh nhiễu thông tin, giảm độ trễ và kiểm soát chi phí token.

#### 3.4. Strands: Controlled Agent Orchestration
- Giới thiệu **Strands** — framework giúp điều phối vòng lặp suy luận và thực thi công cụ của Agent theo hướng có kiểm soát thay vì để mô hình tự do quyết định hoàn toàn.
- Làm rõ cách thiết kế luồng điều phối (*orchestration*), ràng buộc điều kiện thực thi tool, xử lý ngoại lệ và kết hợp kiểm soát của con người khi cần thiết để đảm bảo hành vi của Agent luôn nhất quán và dự đoán được.

---

### 4. Bài học cá nhân rút ra

Với phần việc Thành viên 1 của Project F, mình liên hệ chủ đề AgentCore với hai nguyên tắc đang dùng trong backend:

- Danh tính và quyền truy cập phải được kiểm tra trước khi một công cụ hay API động tới dữ liệu thành viên và sự kiện.
- Luồng AI nên có log và giới hạn rõ ràng. Project F có thể tham khảo các ý tưởng này về sau; phần việc hiện tại của mình không triển khai AgentCore.

---

### 5. Tài liệu tham khảo

- [AWS Documentation – Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AWS Documentation – Amazon Bedrock AgentCore Gateway & Authorization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [AWS Documentation – Amazon Bedrock AgentCore Memory & Identity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [AWS Documentation – Observability for AgentCore with CloudWatch & AWS X-Ray](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Strands Agents SDK Documentation – Controlled Agent Orchestration](https://strandsagents.com/latest/)

![Event 3 Participation Photo](/fcj-workshop-NguyenTrongHieu/images/4-event/cloud-mastery.png)

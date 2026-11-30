---
title: "Event 1 - The Thinking Behind Building the Bot"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch: The Thinking Behind Building the Bot

Buổi talkshow **The Thinking Behind Building the Bot** do **CMC Global** phối hợp cùng cộng đồng **VietAWS** tổ chức mang đến góc nhìn thực tế về cách thiết kế và vận hành **AI Agent**: từ tư duy giải quyết bài toán lập trình, ứng dụng trong quy trình doanh nghiệp cho đến việc kiểm soát ranh giới trao quyền cho bot.

---

### 1. Thông tin chung

| Mục | Thông tin chi tiết |
| :--- | :--- |
| **Tên sự kiện** | Talkshow: The Thinking Behind Building the Bot — CMC Global × VietAWS |
| **Ngày tổ chức** | Thứ Bảy, ngày 26/09/2026 |
| **Thời gian** | 09:00 – 12:00 (UTC+7) |
| **Địa điểm** | Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, Phường Sài Gòn, TP. Hồ Chí Minh |
| **Đơn vị tổ chức** | CMC Global × VietAWS |
| **Vai trò tham gia** | Người tham dự |
| **Diễn giả tiêu biểu** | - **Anh Bùi Nhật Trường** – Technical Leader, CMC Global <br> - **Anh Nguyễn Gia Hưng** – Head of Solutions Architect, AWS |

---

### 2. Mục tiêu cá nhân khi tham gia

- Tìm hiểu cách doanh nghiệp thiết kế AI Agent có kiểm soát quyền và ngữ cảnh.
- Liên hệ các nguyên tắc đó với xác thực và phân quyền API Member/Event của Project F.

---

### 3. Diễn biến & Các nội dung chính của sự kiện

#### 3.1. Lịch trình chương trình

| Thời gian (UTC+7) | Hoạt động | Nội dung chính |
| :--- | :--- | :--- |
| **09:00 – 09:30** | Buildathon Kickoff | Giới thiệu thử thách, mục tiêu, tiêu chí đánh giá và tổng quan về AWS Cloud, GenAI. |
| **09:30 – 09:45** | Ice-breaking | Hoạt động làm quen, kết nối giữa các thành viên tham dự. |
| **09:45 – 10:30** | Talkshow: Building a Career in Cloud & AI | Chia sẻ góc nhìn thực tế từ ngành, kinh nghiệm làm dự án và cơ hội nghề nghiệp. |
| **10:30 – 10:45** | Q&A | Giải đáp trực tiếp các thắc mắc về AWS, GenAI, chứng chỉ và thử thách kỹ thuật. |
| **10:45 – 11:15** | AI Agent Challenge | Trao đổi chuyên sâu về Prompt Engineering, RAG, Knowledge Base và các khái niệm cốt lõi của Agent. |
| **11:15 – 11:20** | Closing Remarks | Tổng kết buổi chia sẻ, giới thiệu tài liệu học tập và hoạt động cộng đồng. |

#### 3.2. Tư duy đằng sau việc xây dựng AI Agent
Phần thảo luận của diễn giả xoáy sâu vào cách một AI Agent tiếp nhận ngữ cảnh, quản lý bộ nhớ, tự quyết định bước xử lý tiếp theo và đóng vai trò như một người đồng đội hỗ trợ lập trình viên. Từ bài toán phát triển phần mềm thực tế tại doanh nghiệp, buổi chia sẻ đặt ra câu hỏi quan trọng: *Đâu là phần việc nên giao cho bot tự xử lý, và hệ thống chỉ nên được trao quyền tự quyết đến mức nào?* Ngoài nội dung kỹ thuật, chương trình còn tạo không gian để sinh viên kết nối trực tiếp, trao đổi và phỏng vấn cùng đại diện doanh nghiệp.

#### 3.3. Demo thực tế: Phối hợp Business – Dev trái múi giờ và QA
Phần ấn tượng nhất với mình là kịch bản demo tình huống đội Business và đội Development làm việc ở hai múi giờ khác nhau:
- Khi đội Dev đã hết giờ làm việc, phía Business tạo một ticket yêu cầu mới để AI Agent tiếp nhận thay.
- Agent tự động phân tích yêu cầu, thực hiện các bước xử lý trong phạm vi cho phép, ghi chú lại toàn bộ tiến độ công việc lẫn các vấn đề phát sinh, sau đó gửi thông báo tổng hợp để Dev nắm bắt ngay khi bắt đầu ca làm việc hôm sau.
- Kịch bản này cho thấy rõ giá trị của Agent trong việc duy trì mạch ngữ cảnh và hỗ trợ làm việc bất đồng bộ (async) giữa các bộ phận.

---

### 4. Bài học cá nhân rút ra

Từ góc nhìn người phụ trách Backend Core và phân quyền sự kiện của Project F, mình rút ra hai điểm:

- AI Agent chỉ nên gọi công cụ trong phạm vi quyền rõ ràng. JWT và quyền sự kiện cần được kiểm tra ở backend trước khi truy cập dữ liệu hoặc thực hiện hành động.
- Ngữ cảnh từ ticket, tài liệu và lịch sử hội thoại cần đi kèm nguồn dữ liệu và người chịu trách nhiệm; không thay thế validation hay bước phê duyệt của con người.

---

### 5. Tài liệu tham khảo

- [AWS Documentation – How Amazon Bedrock Agents Work (Orchestration & Execution Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html)
- [AWS Documentation – Amazon Bedrock Knowledge Bases (RAG)](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [AWS Documentation – Enable Session Memory in Amazon Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-memory.html)
- [AWS Documentation – User Confirmation for Action Groups (Human-in-the-Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-confirm.html)
- [AWS Documentation – Monitor Amazon Bedrock Agents with CloudWatch & Traces](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-monitoring.html)

![Event 1 Participation Photo](/fcj-workshop-NguyenTrongHieu/images/4-event/thinking-behind-bot.png)
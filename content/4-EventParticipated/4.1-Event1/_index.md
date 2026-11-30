---
title: "Event 1 - The Thinking Behind Building the Bot"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Recap: The Thinking Behind Building the Bot

The talkshow **The Thinking Behind Building the Bot**, organized by **CMC Global** in collaboration with the **VietAWS** community, provided practical insights into how to design and operate an **AI Agent**: from problem-solving mindsets in software development and enterprise workflow applications to controlling the boundaries of permissions granted to bots.

---

### 1. General Information

| Item | Details |
| :--- | :--- |
| **Event Name** | Talkshow: The Thinking Behind Building the Bot — CMC Global × VietAWS |
| **Date** | Saturday, 26/09/2026 |
| **Time** | 09:00 – 12:00 (UTC+7) |
| **Location** | 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City |
| **Organizers** | CMC Global × VietAWS |
| **Role** | Attendee |
| **Featured Speakers** | - **Mr. Bui Nhat Truong** – Technical Leader, CMC Global <br> - **Mr. Nguyen Gia Hung** – Head of Solutions Architect, AWS |

---

### 2. My Goals for Attending

- Learn how enterprises design AI agents with controlled permissions and context.
- Relate those principles to authentication and Member/Event API authorization in Project F.

---

### 3. Event Proceedings & Key Highlights

#### 3.1. Program Schedule

| Time (UTC+7) | Activity | Key Content |
| :--- | :--- | :--- |
| **09:00 – 09:30** | Buildathon Kickoff | Introduction to the challenge, objectives, evaluation criteria, and an overview of AWS Cloud and GenAI. |
| **09:30 – 09:45** | Ice-breaking | Networking and ice-breaking activities among attendees. |
| **09:45 – 10:30** | Talkshow: Building a Career in Cloud & AI | Sharing practical industry perspectives, project experience, and career opportunities. |
| **10:30 – 10:45** | Q&A | Direct Q&A session covering AWS, GenAI, certifications, and technical challenges. |
| **10:45 – 11:15** | AI Agent Challenge | In-depth discussion on Prompt Engineering, RAG, Knowledge Bases, and core Agent concepts. |
| **11:15 – 11:20** | Closing Remarks | Wrapping up the sharing session, introducing learning materials and community activities. |

#### 3.2. The Thinking Behind Building an AI Agent
The speakers' discussion delved deeply into how an AI Agent ingests context, manages memory, autonomously decides the next processing step, and acts as a teammate supporting developers. Drawing from real-world enterprise software development challenges, the session raised a crucial question: *Which tasks should be delegated to a bot to handle autonomously, and to what extent should a system be granted decision-making authority?* Beyond technical content, the event also created space for students to connect directly, network, and interview with company representatives.

#### 3.3. Live Demo: Cross-Timezone Business – Dev Collaboration and QA
The most impressive part for me was the demo scenario featuring a Business team and a Development team working in two different time zones:
- When the Dev team had finished their working hours, the Business side created a new request ticket for the AI Agent to take over.
- The Agent automatically analyzed the request, executed processing steps within its permitted scope, logged all work progress as well as arising issues, and then sent a consolidated summary notification so the Dev team could catch up immediately at the start of their shift the next day.
- This scenario clearly demonstrated the value of an Agent in maintaining contextual continuity and supporting asynchronous (async) collaboration across departments.

---

### 4. Personal Takeaways

From my responsibility for Project F's backend foundation and event authorization, I took away two points:

- An AI agent should only call tools within explicit permissions. The backend must check JWTs and event roles before any data access or action.
- Context from tickets, documents, and conversations needs a clear source and owner. It does not replace validation or human approval.

---

### 5. References

- [AWS Documentation – How Amazon Bedrock Agents Work (Orchestration & Execution Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html)
- [AWS Documentation – Amazon Bedrock Knowledge Bases (RAG)](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [AWS Documentation – Enable Session Memory in Amazon Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-memory.html)
- [AWS Documentation – User Confirmation for Action Groups (Human-in-the-Loop)](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-confirm.html)
- [AWS Documentation – Monitor Amazon Bedrock Agents with CloudWatch & Traces](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-monitoring.html)

![Event 1 Participation Photo](/fcj-workshop-NguyenTrongHieu/images/4-event/thinking-behind-bot.png)
---
title: "Event 3 - Cloud Mastery"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: Cloud Mastery

The **Cloud Mastery** event delved into technical architectures and best practices for bringing **AI Agent** systems into production reliably, safely, and securely. The sessions revolved around **Amazon Bedrock AgentCore**, gateway-level authorization, context engineering strategies, and controlled agent orchestration using the **Strands** framework.

**Verification note:** Nguyen Trong Hieu supplied the 14 November date and participation photo. The speaker list and technical topics below came from Phong's reference report, which states 14 October; check the 14 November agenda before submission.

---

### 1. Event Details

| Item | Details |
| :--- | :--- |
| **Event Name** | Cloud Mastery |
| **Date** | Saturday, November 14, 2026 |
| **Time** | 09:00 – 17:00 (UTC+7) |
| **Location** | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| **Speakers** | To be checked against the 14 November 2026 agenda |
| **Role** | Attendee |

---

### 2. My Goals for Attending

- Explore identity, authorization, and context controls in AI-agent workflows.
- Identify lessons for Project F backend security without claiming to have implemented AgentCore.

---

### 3. Main Content & Key Highlights

#### 3.1. Core Services in Amazon Bedrock AgentCore
The sessions broke down the foundational services required to operate enterprise-grade AI agents without building infrastructure from scratch:
- **AgentCore Runtime:** A serverless execution environment providing per-session isolation on microVMs, supporting long-running workloads (up to several hours), auto-scaling, and Agent-to-Agent (A2A) communication.
- **AgentCore Gateway:** Acts as a unified bridge that transforms existing APIs, **AWS Lambda** functions, **OpenAPI/Smithy** specs, or **MCP servers** into standardized tools for agents, while providing centralized access control and model routing/fallback.
- **AgentCore Memory:** Manages both short-term memory (in-session context) and long-term memory (persisting facts, preferences, summaries, and knowledge across sessions) without requiring developers to manage separate databases.
- **AgentCore Identity:** Handles identity management, **JWT/OAuth** authentication, and least-privilege access delegation when an agent acts on behalf of a user across AWS resources or third-party services.
- **AgentCore Observability:** Captures step-by-step traces, logs, and metrics for agent execution (reasoning latency, tool invocations, costs, and states), integrating natively with **OpenTelemetry**, **Amazon CloudWatch**, and **AWS X-Ray**.

#### 3.2. Authorization in Bedrock AgentCore Gateway
- When an agent can invoke multiple tools via MCP or REST APIs, enforcing access control at the gateway layer is critical.
- The session walked through inbound authentication (JWT/OAuth) paired with outbound authorization via **AgentCore Identity**, ensuring the agent only invokes permitted tools and accesses data scopes authorized for the active user.

#### 3.3. Building Context for Agents
- Agent output quality directly depends on how accurate and well-structured the context supplied to the model is.
- The session covered combining active session context, long-term memory from **AgentCore Memory**, and external retrieval (Knowledge Bases), while pruning unnecessary context to reduce noise, lower latency, and control token costs.

#### 3.4. Strands: Controlled Agent Orchestration
- Introduced **Strands**, a framework designed to orchestrate an agent's reasoning and tool-execution loop in a controlled manner rather than leaving decisions entirely unconstrained.
- Highlighted how to structure orchestration flows, enforce tool execution guardrails, handle exceptions, and incorporate human oversight so agent behavior remains predictable and consistent.

---

### 4. Personal Takeaways

As Project F's Member 1, I connected the AgentCore discussion with two backend principles:

- Identity and access permissions must be checked before a tool or API touches member and event data.
- AI workflows need logging and clear boundaries. Project F may use these ideas later; my current work does not implement AgentCore.

---

### 5. References

- [AWS Documentation – Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AWS Documentation – Amazon Bedrock AgentCore Gateway & Authorization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [AWS Documentation – Amazon Bedrock AgentCore Memory & Identity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [AWS Documentation – Observability for AgentCore with CloudWatch & AWS X-Ray](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Strands Agents SDK Documentation – Controlled Agent Orchestration](https://strandsagents.com/latest/)

![Event 3 Participation Photo](/fcj-workshop-NguyenTrongHieu/images/4-event/cloud-mastery.png)

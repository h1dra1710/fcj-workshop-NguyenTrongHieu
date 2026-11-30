---
title: "Self-evaluation"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Self-evaluation of my Project F work

As Project F's Member 1, I work on **Backend Core, club members, event series and seasons, and organizer assignments**. My AWS track covers networking, Security Groups, IAM, and backend deployment through ECR, ALB, and ECS Fargate. This draft is grounded in changes visible in the [Project F repository](https://github.com/kazetani-SE/Project-F); personal AWS lab outcomes still need supporting screenshots and configuration evidence.

| Area | Verifiable work |
| --- | --- |
| Backend foundation | Response and validation handling, error handling, and the Member/Event feature structure. |
| Member 1 features | Auth, Member/Event/Organizer integration, authorization checks, and event loading fixes. |
| Team collaboration | PR feedback and cross-feature data contract reviews. |
| AWS infrastructure | VPC, Security Group, IAM, ECS/ALB, and pipeline documentation; console evidence still needs review. |

## Lessons learned

- Keep authentication, authorization, and business data behind the backend rather than querying the database from the frontend.
- Organize backend code by feature with clear DTO, mapper, repository, and service boundaries.
- Align architecture documentation with the actual deployment: Project F currently uses **ECS Fargate + ALB** instead of the original EC2 + Nginx proposal.

## Areas to improve

- Rerun PostgreSQL integration tests when Docker Engine is available and record reproducible results.
- Add AWS Console evidence for VPC/ALB/ECS/IAM and test the deployed API directly.
- Reconcile the architecture documentation with the team's current deployment.

**Personal rating and reflection:** *To be confirmed by Nguyen Trong Hieu before submission.*
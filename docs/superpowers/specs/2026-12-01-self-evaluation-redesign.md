# Self-Evaluation Redesign

## Goal

Rewrite the English and Vietnamese self-evaluation pages using the approved internship evaluation format while preserving the original Project F experience, lessons learned, and improvement areas.

## Files

- `content/6-Self-evaluation/_index.md`
- `content/6-Self-evaluation/_index.vi.md`

## Content Structure

Each language version will contain:

1. An internship overview naming Amazon Web Services Viet Nam Company Limited and the period from 14/09/2026 to 14/12/2026.
2. A personalized Project F summary covering Backend Core, club members, event series and seasons, organizer assignments, AWS networking, Security Groups, IAM, ECR, ALB, and ECS Fargate.
3. A work-ethic paragraph describing task completion, compliance with workplace processes, collaboration, and feedback.
4. A 12-row evaluation table using the approved Good, Fair, and Average selections.
5. A Needs Improvement section combining the requested soft-skill improvements with the original technical and evidence-related improvements.

## Rating Mapping

| No. | Criterion | Rating |
| --- | --- | --- |
| 1 | Professional knowledge and skills | Good |
| 2 | Ability to learn | Fair |
| 3 | Proactiveness | Good |
| 4 | Sense of responsibility | Good |
| 5 | Discipline | Average |
| 6 | Progressive mindset | Fair |
| 7 | Communication | Fair |
| 8 | Teamwork | Good |
| 9 | Professional conduct | Good |
| 10 | Problem-solving skills | Fair |
| 11 | Contribution to project/team | Good |
| 12 | Overall | Good |

## Preserved Original Ideas

- Authentication, authorization, and business data stay behind the backend rather than being queried directly from the frontend.
- Backend code is organized by feature with clear DTO, mapper, repository, and service boundaries.
- Architecture documentation reflects the actual ECS Fargate and ALB deployment instead of the initial EC2 and Nginx proposal.
- PostgreSQL integration tests need reproducible Docker-backed results.
- AWS Console evidence for VPC, ALB, ECS, and IAM needs to be recorded and the deployed API needs direct testing.
- Team collaboration includes pull-request feedback and cross-feature data-contract review.

## Improvement Areas

- Strengthen discipline and adherence to company and organizational procedures.
- Improve systematic problem-solving.
- Improve daily and professional communication, including situational handling.
- Rerun PostgreSQL integration tests with Docker and retain reproducible evidence.
- Add AWS Console evidence and direct deployed API test results.
- Keep architecture documentation aligned with the deployed system.

## Language and Formatting

- The English and Vietnamese pages must convey equivalent meaning in natural language.
- Preserve the existing Hugo front matter and navigation structure.
- Use Markdown tables and the exact symbols `✅` and `☐` for ratings.
- Replace the current self-evaluation body rather than appending a duplicate section.

## Verification

- Confirm all 12 criteria and rating selections appear in both files.
- Confirm the company, dates, project responsibilities, original lessons, and improvement areas appear in both languages.
- Confirm no confirmation placeholder remains.
- Run `git diff --check` and inspect the final diff for unrelated changes.

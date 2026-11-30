---
title: "Team Technical Articles"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section presents three Project F team articles, adapted from [Nguyen Huy Phong's report](https://github.com/kazetani-SE/fcj-workshop-NguyenHuyPhong/tree/main/content/3-BlogsPosted). The direct publication links and my individual contributions still need to be supplied before submission.

### [Blog 1 - The Journey of Deploying a System to AWS: From HTTP, Domainless HTTPS to 3 Ways of Building a Load Balancer](3.1-Blog1/)
Recounts the step-by-step evolution of a frontend + backend system on AWS: starting from a basic HTTP setup with Amazon S3 and EC2, enabling HTTPS without purchasing a custom domain using Amazon CloudFront (with Origin Access Control for S3 and path-based routing `/api/*`), and experimenting with 3 load balancing approaches (client-side round-robin, self-hosted Nginx reverse proxy on EC2, and AWS-managed load balancing).

### [Blog 2 - Cost Optimization Options for ECS Fargate & RDS](3.2-Blog2/)
Analyzes common cost traps in a multi-AZ 3-tier AWS architecture (NAT Gateways, over-provisioned 24/7 compute/RDS, orphaned Public IPv4 addresses, and fixed-fee services) and presents 5 practical FinOps strategies: replacing NAT Gateways with a 3-tier Security Group shield + S3 Gateway Endpoint, load-based ECS Auto Scaling (`Min=1`, `Max=2`), RDS Single-AZ with Storage Autoscaling, Public IPv4 auditing, and maximizing AWS Free Tier / Always Free limits.

### [Blog 3 - Direct S3 Uploads with Pre-signed URLs](3.3-Blog3/)
Explains how the backend checks authorization and signs an upload URL, the browser sends the file directly to S3, and metadata is recorded after the result is confirmed. This is a team topic outside Member 1's primary ownership.

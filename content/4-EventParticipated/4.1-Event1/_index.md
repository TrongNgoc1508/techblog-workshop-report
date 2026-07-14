---
title: "Event 1"
date: 2026-06-27
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## Event Report: “FC Community Day” (Online)

### Event Information

- **Event name:** FC Community Day
- **Format:** Community event presented on-site and livestreamed on YouTube
- **Date:** June 27, 2026
- **Role:** Online participant
- **Audience:** Students, early-career professionals, and cloud practitioners

### Event Objectives

- Share practical career experiences from people working in cloud engineering.
- Introduce Vietnamese Voice AI and the challenges of building reliable voice interactions.
- Present AI-assisted approaches to incident investigation and cloud operations.
- Discuss applications of AI in recruitment and human-resource workflows.
- Raise awareness of security, human oversight, and responsible enterprise AI adoption.

### Speakers

- **Steve Trần:** cloud career development and the Cloud Thinker platform.
- **Hiếu Nghị, Anh Kiệt, and Anh Trung:** Voice AI for Vietnamese users.
- **Nguyên and Bảo from Cloud Kinetics:** an AI agent for DevOps operations.
- **Trưởng and Minh Anh from Noventis:** AI applications in enterprise human resources.
- **Toàn Nguyễn and Hiếu Nghị:** secure enterprise AI, Amazon Q, and MCP integration concepts.

### Key Content

#### Steve Trần — Cloud Career and AI-Assisted Operations

The session emphasized that cloud careers develop through continuous learning, practical projects, and the ability to adapt as cloud and AI tools evolve. The Cloud Thinker example demonstrated how AI can help engineers collect operational context, investigate incidents, and review cost or security information more quickly. A key point was that important production decisions should still include human approval instead of being delegated completely to automation.

#### Voice AI in Vietnam

The speakers described a common Voice AI pipeline: audio input, Speech-to-Text, a language model, and Text-to-Speech. Vietnamese introduces additional difficulties because a useful system must handle regional accents, tones, natural pauses, and different speaking styles. Reliable products also need streaming, version control, audit logs, monitoring, and a safe hand-off to a human operator when confidence is low.

#### DevOps AI Agent by Cloud Kinetics

The DevOps segment focused on the time engineers spend collecting fragmented logs and reconstructing incident context. An AI-assisted workflow can receive an alert, gather evidence, generate and test hypotheses, and then propose a mitigation for human review. The presentation reinforced that automation is most useful when it improves observability and response time while preserving control over changes to a live system.

#### AI and Human Resources

The HR use case showed how AI can support CV analysis, skill matching, job-description preparation, and candidate comparison. The discussion did not treat AI as the final decision maker; recruitment decisions still require human judgment, clear evaluation criteria, and careful handling of personal information.

#### Secure Enterprise AI with Amazon Q and MCP

The final topic highlighted the need to protect internal data when AI tools connect to enterprise systems. The main lesson was to define identity, permissions, network boundaries, encryption, logging, and approval points before allowing an AI agent to call business tools. This topic was presented as an enterprise architecture lesson, not as a component deployed in TechBlog.

### Lessons Learned

- Cloud and AI systems are most valuable when they solve a measurable operational or user problem.
- Vietnamese Voice AI requires language-specific engineering rather than assuming an English-oriented model will work without adaptation.
- Good incident response depends on useful logs and context; AI can assist investigation but should not bypass human approval.
- AI can accelerate HR processes, but privacy and final human judgment remain important.
- Practical projects and depth in a small number of core skills are more valuable than collecting tools or certificates without implementation experience.

### Application to the TechBlog Project

- The DevOps discussion reinforced the decision to collect Spring Boot logs in CloudWatch Logs and check `systemd`, application logs, port `8080`, and EC2 metrics during troubleshooting.
- Human approval in operational automation is similar to TechBlog moderation: Writer posts move through `PENDING`, `APPROVED`, or `REJECTED` states under Admin control.
- The security discussion supported the use of an EC2 IAM Role, a private S3 bucket, private RDS access, and redacted credentials in the workshop report.
- The event also suggested a future direction for log analysis and operational assistance, but no AI agent or MCP component is claimed as part of the current TechBlog deployment.

### Event Experience

The event connected career guidance with concrete demonstrations in Voice AI, DevOps, HR, and enterprise security. The most useful part for my current project was the operational perspective: a working application needs observable logs, controlled permissions, clear recovery steps, and human review—not only source code that runs successfully.

#### Participation Evidence

<!-- TODO: Add the student's own screenshot from the FC Community Day livestream. Hide account names, email, chat messages, and other personal information before publication. -->

Overall, FC Community Day helped me see how cloud and AI are being applied to real operational and business problems. It also reinforced the importance of combining technical fundamentals, responsible automation, and continuous learning while completing the TechBlog workshop.

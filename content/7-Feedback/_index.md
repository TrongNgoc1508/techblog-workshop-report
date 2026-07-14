---
title: "Sharing and Feedback"
date: 2026-07-14
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Overall Evaluation

The Workforce Bootcamp - First Cloud AI Journey program gave me an opportunity to study AWS through both guided content and a practical group project. Developing and deploying TechBlog helped connect cloud concepts with a Java/Spring Boot application that I could build, test, troubleshoot, and explain from end to end.

### 1. Learning Environment

The combination of self-study, technical milestones, and a shared project encouraged active learning. Instead of stopping at service definitions, I had to decide how Amazon EC2, Amazon RDS for MySQL, Amazon S3, AWS IAM, Amazon SES, and Amazon CloudWatch fit the existing TechBlog architecture. This made the learning process practical and easier to remember.

### 2. Mentor and Program Support

The review process encouraged me to verify configurations, explain design choices, and correct inaccurate assumptions. I especially valued feedback that required the report to distinguish implemented services from future improvements. For future cohorts, an early checklist covering architecture evidence, security boundaries, cost control, and final-report expectations would make this process even clearer.

### 3. Relevance to My Major

The project was directly related to Information Technology. It combined Java web development, authentication and authorization, relational databases, Linux process management, networking rules, object storage, cloud monitoring, troubleshooting, and technical documentation. The work therefore strengthened both my software-development foundation and my understanding of cloud operations.

### 4. Learning and Skill Development

I gained practical experience in packaging a Spring Boot application, running it with `systemd`, connecting EC2 to a private RDS database, protecting S3 objects, using temporary IAM Role credentials, integrating SES in Sandbox, collecting application logs with CloudWatch Agent, and reviewing a CPU alarm. I also improved bilingual documentation, cost awareness, problem analysis, and evidence-based reporting.

### 5. Teamwork and Project Coordination

TechBlog was the shared technical project of group TTV. Maintaining one common AWS demo environment helped the group avoid duplicated resources and inconsistent configurations. Dividing responsibilities across infrastructure, application/database verification, storage/security, and monitoring/documentation was useful, while shared review of Proposal and Workshop content helped keep the final architecture consistent.

### 6. Program Organization

The program provided enough flexibility for independent exploration and practical troubleshooting. A useful improvement would be to schedule more formal checkpoints before the final stage—for example, one review after the initial architecture, one after deployment, and one focused on evidence and presentation. This could reduce late corrections and help students identify missing screenshots or security issues earlier.

## Additional Questions

### What was the most satisfying result?

The most satisfying result was seeing TechBlog operate as one complete AWS demo: Spring Boot running on EC2, business data stored in private RDS MySQL, new images managed in private S3, administrator registration notifications sent through SES, and application logs available in CloudWatch. Resolving real issues such as HTTP 413, connectivity errors, and runtime configuration also made the outcome more meaningful.

### What could be improved for future participants?

Future participants would benefit from receiving a standard evidence checklist earlier. It could cover architecture diagrams, IAM permissions, Security Group rules, cost alerts, deployment logs, functional test cases, redaction requirements, and cleanup steps. Short review sessions on Git collaboration and final presentation structure would also be helpful.

### Would I recommend the program to other students?

Yes. I would recommend it to students who want to turn cloud theory into a working project and are prepared to research, test, document, and troubleshoot independently. The value comes not only from learning service names, but from understanding how services interact with an actual application and how to explain the resulting architecture responsibly.

## Suggestions and Expectations

- Provide the final report rubric and required evidence list near the beginning of the program.
- Add milestone reviews for architecture, security, cost, deployment verification, and presentation readiness.
- Include more short exercises on IAM least privilege, log analysis, backup/restore testing, and common deployment failures.
- Encourage each group to maintain one verified architecture inventory so that all report sections describe the same implementation state.
- Continue supporting hands-on projects that let students connect their existing programming stack with AWS instead of requiring every group to use the same application architecture.

I would like to continue developing TechBlog after the program by improving IAM permissions, adding HTTPS and a domain when appropriate, strengthening automated tests and database migrations, and practicing backup and recovery. I appreciate the learning opportunity and the feedback that helped turn the project into a more accurate, secure, and defendable workshop report.

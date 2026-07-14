---
title: "Self-Assessment"
date: 2026-07-14
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

## Personal Reflection

During the Workforce Bootcamp - First Cloud AI Journey internship program, I had the opportunity to connect university knowledge with a practical cloud project. As a member of group TTV, I contributed to the shared TechBlog project: a Java 17 and Spring Boot 3.5.12 monolithic MVC application using Thymeleaf, Spring Security, Spring Data JPA/Hibernate, and MySQL.

The project helped me understand the complete path from local development to an AWS demo environment. This included preparing AWS Budgets, deploying the Spring Boot JAR on Amazon EC2 with `systemd`, moving the database to private Amazon RDS for MySQL, integrating private Amazon S3 image storage, using an EC2 IAM Role instead of static credentials, sending administrator registration notifications through Amazon SES, and monitoring the application with Amazon CloudWatch.

Sections 2, 3, and 5 are shared deliverables of group TTV. This section is my individual reflection on the knowledge, working habits, and skills developed while contributing to those deliverables.

## Self-Assessment Criteria

| No. | Criterion | Evidence from the TechBlog project | Good | Fair | Average |
|---:|---|---|:---:|:---:|:---:|
| 1 | Professional knowledge and technical skills | Applied Java, Spring Boot MVC, MySQL, Linux, AWS deployment, security, storage, email, and monitoring knowledge to one working system. | ☑ | ☐ | ☐ |
| 2 | Learning ability | Learned unfamiliar AWS services and connected them to the existing monolithic application without redesigning the business architecture. | ☑ | ☐ | ☐ |
| 3 | Initiative | Investigated deployment requirements, compared cost-conscious choices, and documented verified implementation details. | ☑ | ☐ | ☐ |
| 4 | Responsibility | Preserved existing Reader, Writer, and Admin functions while checking database, image, email, and operational flows after changes. | ☑ | ☐ | ☐ |
| 5 | Discipline | Followed the project scope, avoided exposing credentials, maintained bilingual documentation, and completed assigned milestones. | ☑ | ☐ | ☐ |
| 6 | Openness to improvement | Accepted review feedback and repeatedly corrected architecture statements, menu structure, language consistency, and technical evidence. | ☐ | ☑ | ☐ |
| 7 | Communication | Prepared step-by-step workshop content and diagrams, but still need to make technical explanations more concise during presentations. | ☐ | ☑ | ☐ |
| 8 | Teamwork | Worked within the shared TTV scope and maintained consistent Proposal, Blogs Posted, and Workshop deliverables for the group. | ☑ | ☐ | ☐ |
| 9 | Professional conduct | Used placeholders for secrets, respected least-privilege principles, and distinguished implemented resources from future improvements. | ☑ | ☐ | ☐ |
| 10 | Problem solving | Traced and handled issues involving SSH access, RDS connectivity, service startup, S3 image delivery, and HTTP 413 uploads. | ☑ | ☐ | ☐ |
| 11 | Contribution to the project | Helped produce a demonstrable TechBlog deployment with EC2, RDS, S3, SES, CloudWatch, and bilingual workshop documentation. | ☑ | ☐ | ☐ |
| 12 | Overall assessment | Completed the internship project objectives while identifying clear technical and personal improvement areas. | ☑ | ☐ | ☐ |

## Strengths Developed

- I can explain why the TechBlog monolithic MVC architecture is deployed directly as a Spring Boot JAR instead of being described as a separate frontend and API system.
- I gained practical experience connecting application requirements with Amazon EC2, Amazon RDS for MySQL, Amazon S3, AWS IAM, Amazon SES, and Amazon CloudWatch.
- I became more careful about security boundaries: private database access, private S3 objects, temporary IAM Role credentials, redacted documentation, and the limitations of an HTTP demo environment.
- I improved troubleshooting skills by checking logs, service status, network rules, environment variables, database connectivity, and application behavior instead of relying on assumptions.
- I learned to write bilingual technical documentation that distinguishes verified implementation results from proposed future improvements.

## Areas for Improvement

- Deepen AWS security knowledge by replacing the current broad S3 managed policy with a bucket-and-prefix-scoped least-privilege policy.
- Improve automated testing, database migration, and deployment automation skills so future releases depend less on manual verification.
- Practice presenting architecture and troubleshooting results more concisely, especially when explaining the relationship among EC2, RDS, S3, SES, and CloudWatch.
- Plan screenshot collection and evidence review earlier so the final report can be completed with fewer last-minute documentation changes.
- Continue studying HTTPS, domain configuration, backup and recovery testing, and scalable architecture before applying them to a production-oriented environment.

## Overall Reflection

The most important result of this internship was not only making TechBlog accessible from AWS, but also learning how to verify what was actually implemented, control cost, protect sensitive information, and communicate system limitations honestly. The project strengthened my cloud foundation and gave me a clearer direction for improving backend, DevOps, security, and technical communication skills.

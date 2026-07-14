---
title: "Tự đánh giá"
date: 2026-07-14
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

## Nhìn lại quá trình cá nhân

Trong chương trình thực tập Workforce Bootcamp - First Cloud AI Journey, em có cơ hội kết nối kiến thức ở trường với một dự án cloud thực tế. Với vai trò thành viên nhóm TTV, em tham gia đóng góp cho dự án chung TechBlog: ứng dụng monolithic MVC sử dụng Java 17, Spring Boot 3.5.12, Thymeleaf, Spring Security, Spring Data JPA/Hibernate và MySQL.

Dự án giúp em hiểu toàn bộ quá trình chuyển một ứng dụng từ môi trường local lên môi trường demo AWS. Các công việc bao gồm chuẩn bị AWS Budgets, triển khai Spring Boot JAR lên Amazon EC2 bằng `systemd`, chuyển database sang Amazon RDS for MySQL private, tích hợp lưu trữ ảnh bằng Amazon S3 private, dùng EC2 IAM Role thay cho static credential, gửi thông báo đăng ký tài khoản đến quản trị viên qua Amazon SES và theo dõi ứng dụng bằng Amazon CloudWatch.

Phần 2, 3 và 5 là sản phẩm dùng chung của nhóm TTV. Phần này là đánh giá cá nhân của em về kiến thức, thói quen làm việc và kỹ năng đã phát triển trong quá trình đóng góp cho các nội dung chung đó.

## Bảng tiêu chí tự đánh giá

| STT | Tiêu chí | Minh chứng từ dự án TechBlog | Tốt | Khá | Trung bình |
|---:|---|---|:---:|:---:|:---:|
| 1 | Kiến thức chuyên môn và kỹ năng kỹ thuật | Áp dụng kiến thức Java, Spring Boot MVC, MySQL, Linux, AWS deployment, bảo mật, lưu trữ, email và monitoring vào một hệ thống hoạt động được. | ☑ | ☐ | ☐ |
| 2 | Khả năng học hỏi | Tìm hiểu các dịch vụ AWS mới và kết nối chúng với ứng dụng monolithic hiện có mà không làm thay đổi kiến trúc nghiệp vụ. | ☑ | ☐ | ☐ |
| 3 | Tính chủ động | Chủ động rà soát yêu cầu triển khai, so sánh lựa chọn tiết kiệm chi phí và ghi nhận các cấu hình đã được xác minh. | ☑ | ☐ | ☐ |
| 4 | Tinh thần trách nhiệm | Giữ nguyên các chức năng Reader, Writer và Admin, đồng thời kiểm tra database, ảnh, email và luồng vận hành sau thay đổi. | ☑ | ☐ | ☐ |
| 5 | Tính kỷ luật | Tuân thủ phạm vi dự án, không để lộ credential, duy trì tài liệu song ngữ và hoàn thành các mốc được giao. | ☑ | ☐ | ☐ |
| 6 | Tinh thần cầu tiến | Tiếp nhận góp ý và nhiều lần chỉnh lại mô tả kiến trúc, cấu trúc menu, tính nhất quán ngôn ngữ và minh chứng kỹ thuật. | ☐ | ☑ | ☐ |
| 7 | Kỹ năng giao tiếp | Có thể viết hướng dẫn workshop và trình bày sơ đồ, nhưng vẫn cần diễn đạt ngắn gọn hơn khi thuyết trình kỹ thuật. | ☐ | ☑ | ☐ |
| 8 | Làm việc nhóm | Làm việc trong phạm vi chung của nhóm TTV và duy trì sự thống nhất giữa Proposal, Blogs Posted và Workshop. | ☑ | ☐ | ☐ |
| 9 | Tác phong chuyên nghiệp | Dùng placeholder cho thông tin bí mật, tôn trọng nguyên tắc least privilege và phân biệt rõ phần đã triển khai với hướng cải tiến. | ☑ | ☐ | ☐ |
| 10 | Kỹ năng giải quyết vấn đề | Phân tích và xử lý các lỗi liên quan SSH, kết nối RDS, khởi động service, hiển thị ảnh S3 và HTTP 413 khi upload. | ☑ | ☐ | ☐ |
| 11 | Mức độ đóng góp cho dự án | Góp phần hoàn thiện bản demo TechBlog với EC2, RDS, S3, SES, CloudWatch và tài liệu workshop song ngữ. | ☑ | ☐ | ☐ |
| 12 | Đánh giá tổng thể | Hoàn thành mục tiêu của dự án thực tập và xác định được các nội dung kỹ thuật, kỹ năng cá nhân cần tiếp tục cải thiện. | ☑ | ☐ | ☐ |

## Điểm mạnh đã phát triển

- Có thể giải thích vì sao TechBlog monolithic MVC được triển khai trực tiếp bằng Spring Boot JAR, không mô tả sai thành frontend và API tách riêng.
- Có kinh nghiệm thực hành kết nối yêu cầu ứng dụng với Amazon EC2, Amazon RDS for MySQL, Amazon S3, AWS IAM, Amazon SES và Amazon CloudWatch.
- Cẩn trọng hơn với ranh giới bảo mật: database private, S3 object private, temporary credential từ IAM Role, tài liệu đã che thông tin nhạy cảm và giới hạn của môi trường HTTP demo.
- Cải thiện khả năng troubleshooting bằng cách kiểm tra log, trạng thái service, network rule, environment variable, kết nối database và hành vi ứng dụng thay vì suy đoán.
- Biết cách viết tài liệu kỹ thuật song ngữ và phân biệt kết quả đã kiểm chứng với hướng phát triển tương lai.

## Nội dung cần cải thiện

- Học sâu hơn về bảo mật AWS để thay policy S3 rộng hiện tại bằng custom least-privilege policy giới hạn theo bucket và prefix.
- Cải thiện kỹ năng automated testing, database migration và deployment automation để giảm phụ thuộc vào kiểm tra thủ công.
- Luyện cách trình bày kiến trúc và kết quả troubleshooting ngắn gọn hơn, đặc biệt khi giải thích mối liên hệ giữa EC2, RDS, S3, SES và CloudWatch.
- Lập kế hoạch thu thập screenshot và rà soát minh chứng sớm hơn để hạn chế chỉnh tài liệu vào giai đoạn cuối.
- Tiếp tục tìm hiểu HTTPS, domain, kiểm thử backup/restore và kiến trúc mở rộng trước khi áp dụng cho môi trường hướng đến production.

## Đánh giá tổng kết

Kết quả quan trọng nhất của kỳ thực tập không chỉ là đưa TechBlog lên AWS, mà còn là học cách xác minh đúng những gì đã triển khai, kiểm soát chi phí, bảo vệ thông tin nhạy cảm và trình bày trung thực các giới hạn của hệ thống. Dự án giúp em củng cố nền tảng cloud và xác định rõ hơn hướng phát triển kỹ năng backend, DevOps, bảo mật và giao tiếp kỹ thuật.

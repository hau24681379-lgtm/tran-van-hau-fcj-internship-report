---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: "<b> 1.10. </b>"
---

**Thời gian:** 23/11 – 27/11/2026  
**Trạng thái:** Hoàn thành giai đoạn tổng hợp Workshop và chuẩn bị bản nộp

## Mục tiêu tuần 10

Chốt nội dung Workshop FLASHRUSH dựa trên dự án nhóm và phần việc cá nhân; hệ thống hóa kiến trúc, hướng dẫn triển khai, kiểm thử, giám sát và dọn dẹp tài nguyên thành báo cáo trên Hugo.

Rà soát nội dung Việt–Anh, nguồn tham khảo và minh chứng để chuẩn bị nộp ngày 30/11/2026. Phân biệt rõ kết quả đã kiểm chứng với các ca kiểm thử còn cần thực hiện trên môi trường triển khai thủ công.

## Công việc trong tuần 10

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tổng hợp phần việc cá nhân trong dự án FLASHRUSH: thiết kế hạ tầng AWS, phát triển tính năng và hỗ trợ tích hợp.<br>Rà soát kiến trúc, luồng đặt hàng và vai trò của từng dịch vụ để hoàn thiện phần giới thiệu giải pháp. | 23/11/2026 | 23/11/2026 | [Mã nguồn FLASHRUSH](https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git)<br>[Tổng quan Workshop]({{< relref "/5-Workshop/5.1-Workshop-overview/" >}}) |
| 3 | Rà soát hướng dẫn triển khai DynamoDB, SQS, Cognito, IAM, Lambda và API Gateway theo thứ tự phụ thuộc.<br>Đối chiếu tên tài nguyên, cấu hình và quyền truy cập; ghi rõ các giá trị người đọc cần thay khi thực hành. | 24/11/2026 | 24/11/2026 | [Triển khai hạ tầng]({{< relref "/5-Workshop/5.3-Infrastructure/" >}})<br>[AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 4 | Hoàn thiện mô tả các ca kiểm thử đăng nhập, phân quyền, đặt hàng, xử lý trùng và theo dõi trạng thái đơn.<br>Đối chiếu kết quả mong đợi với log, dữ liệu và minh chứng hiện có; phân biệt kiểm thử dự án nhóm với kiểm thử môi trường manual. | 25/11/2026 | 25/11/2026 | [Kiểm thử và giám sát]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}})<br>[CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 5 | Tổng hợp phần bảo mật, giả định chi phí, giám sát và hướng dẫn cleanup.<br>Rà soát nội dung Proposal và Workshop, chú thích ảnh, liên kết minh chứng và nội dung Việt–Anh; lập danh sách điểm cần chỉnh trước khi nộp. | 26/11/2026 | 26/11/2026 | [Proposal]({{< relref "/2-Proposal/" >}})<br>[AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| 6 | Chốt bản tổng hợp Workshop cuối tuần; rà soát cấu trúc báo cáo, ảnh, liên kết và các bước kiểm tra build Hugo.<br>Chuẩn bị bàn giao mã nguồn, tài liệu và video demo cho đợt nộp ngày 30/11; ghi nhận các kiểm tra cuối cần hoàn tất trước khi gửi. | 27/11/2026 | 27/11/2026 | [Workshop FLASHRUSH]({{< relref "/5-Workshop/" >}})<br>[Hướng dẫn cleanup]({{< relref "/5-Workshop/5.6-Cleanup/" >}}) |

## Kết quả đạt được trong tuần 10

- Hoàn thành giai đoạn tổng hợp Workshop FLASHRUSH thành báo cáo cá nhân, thể hiện phần đóng góp về hạ tầng AWS, tính năng ứng dụng và phối hợp tích hợp hệ thống.
- Hệ thống hóa tài liệu theo trình tự: tổng quan, chuẩn bị, triển khai hạ tầng, triển khai ứng dụng, kiểm thử và cleanup.
- Hoàn thiện mô tả kịch bản kiểm thử và cách đối chiếu kết quả qua dữ liệu, log, metric và cảnh báo; ghi riêng các kết quả chưa có minh chứng xác nhận.
- Tổng hợp tài liệu, nguồn mã và liên kết video demo để chuẩn bị bản nộp ngày 30/11/2026; lập danh sách rà soát cuối về song ngữ, sơ đồ, cấu hình xuất bản và file đính kèm.

**Phạm vi hoàn thành:** Tuần 10 chốt giai đoạn tổng hợp nội dung Workshop. Việc chỉnh sửa và kiểm tra bản nộp tiếp tục đến ngày gửi; trạng thái này không thay thế kết quả nghiệm thu end-to-end hoặc xác nhận đã xóa hết tài nguyên trên môi trường manual.

## Khó khăn và cách xử lý trong tuần 10

- **Khó phân biệt minh chứng giữa dự án nhóm và môi trường manual:** Ghi rõ nguồn ảnh, môi trường và phạm vi kiểm thử; không dùng kết quả của một môi trường để xác nhận môi trường khác.
- **Nội dung kỹ thuật cần thống nhất giữa nhiều mục và hai ngôn ngữ:** Đối chiếu tên dịch vụ, tài nguyên, thứ tự triển khai và kết quả mong đợi; ghi lại các điểm cần sửa trước khi đóng gói bản nộp.
- **Cleanup có nhiều tài nguyên phụ thuộc nhau:** Trình bày thứ tự dừng truy cập, xử lý queue, vô hiệu hóa CloudFront và xóa tài nguyên; yêu cầu đối chiếu inventory thực tế trước khi kết luận đã dọn sạch.

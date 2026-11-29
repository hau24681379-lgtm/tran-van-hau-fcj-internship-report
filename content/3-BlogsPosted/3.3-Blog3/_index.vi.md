---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON CLOUDWATCH LÀ GÌ? GIÁM SÁT TÀI NGUYÊN VÀ ỨNG DỤNG TRÊN AWS

Amazon CloudWatch là dịch vụ giám sát và quan sát hệ thống (Monitoring & Observability) do Amazon Web Services (AWS) cung cấp, giúp người dùng theo dõi hiệu suất, thu thập nhật ký hoạt động và phát hiện các sự cố trong quá trình vận hành ứng dụng. CloudWatch hỗ trợ giám sát nhiều dịch vụ AWS như Amazon EC2, AWS Lambda, Amazon RDS và Amazon API Gateway, góp phần nâng cao tính ổn định và hiệu quả hoạt động của hệ thống.

Bài viết giới thiệu tổng quan về Amazon CloudWatch, các thành phần chính, cách thức hoạt động và những lợi ích khi sử dụng dịch vụ này trong môi trường điện toán đám mây.

### Các điểm chính cần nắm

- **CloudWatch Metrics:** Thu thập và theo dõi các chỉ số hiệu suất như CPU Utilization, số lượng yêu cầu, thời gian thực thi và số lần xảy ra lỗi.
- **CloudWatch Logs:** Lưu trữ và phân tích nhật ký hoạt động, hỗ trợ lập trình viên kiểm tra và xác định nguyên nhân sự cố.
- **CloudWatch Alarms:** Theo dõi các chỉ số và tự động kích hoạt cảnh báo khi vượt ngưỡng được cấu hình.
- **CloudWatch Dashboards:** Hiển thị dữ liệu giám sát dưới dạng biểu đồ trực quan, giúp người dùng dễ dàng theo dõi tình trạng hệ thống.
- **Giám sát AWS Lambda:** Theo dõi các chỉ số quan trọng như Invocations, Errors, Duration, Throttles và ConcurrentExecutions.
- **Lợi ích:** Giám sát tập trung, phát hiện sự cố, hỗ trợ xử lý lỗi, tự động cảnh báo và tối ưu hiệu quả vận hành hệ thống.

Trong thực tế, Amazon CloudWatch có thể được sử dụng để giám sát ứng dụng Serverless kết hợp Amazon API Gateway, AWS Lambda và Amazon DynamoDB. Khi Lambda gặp lỗi hoặc thời gian xử lý tăng cao, người phát triển có thể sử dụng CloudWatch Metrics và Logs để kiểm tra nguyên nhân, đồng thời thiết lập CloudWatch Alarms để nhận thông báo khi hệ thống xuất hiện dấu hiệu bất thường.

### Hình ảnh minh họa

![Kiến trúc Amazon CloudWatch thể hiện các dịch vụ AWS kết nối với CloudWatch Metrics, Logs, Alarms và Dashboards](/images/3-BlogsPosted/blog3.png)

### Link bài viết

[Đọc bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2332489897515969/?rdid=qED7QurEpjATArQR#)

### Tài liệu tham khảo

- [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon CloudWatch Logs Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/)
- [AWS First Cloud Journey](https://cloudjourney.awsfcaj.com/)

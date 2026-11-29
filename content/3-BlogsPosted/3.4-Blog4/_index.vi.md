---
title: "Blog 4"
date: 2026-11-25
weight: 4
chapter: false
pre: "<b>3.4. </b>"
---

# 3 BẪY CẤU HÌNH NGẦM TRÊN AMAZON CLOUDWATCH KHIẾN BILL AWS TĂNG VỌT CUỐI THÁNG

Khi triển khai các ứng dụng Serverless (**AWS Lambda**, **Amazon API Gateway**) lên AWS, nhiều lập trình viên thường chỉ chú ý tính chi phí theo số lượng request của Lambda mà bỏ qua chi phí lưu trữ và thu thập dữ liệu của **Amazon CloudWatch**. Nếu giữ nguyên các thiết lập mặc định, tài khoản Free Tier rất dễ phát sinh chi phí ngoài ý muốn vào cuối tháng.

Bài viết tổng hợp 3 bẫy cấu hình ngầm phổ biến nhất trên CloudWatch cùng các bước khắc phục triệt để ngay từ giai đoạn khởi tạo hệ thống[cite: 5].

## Các điểm chính cần nắm

* **Bẫy 1 – Giữ chế độ lưu trữ Log mặc định "Never expire":** Mỗi khi hàm AWS Lambda chạy lần đầu, hệ thống tự động tạo một Log Group với thời gian lưu trữ vô thời hạn, khiến dung lượng log cũ tích lũy liên tục và phát sinh phí lưu trữ hàng tháng.
* **Cách khắc phục Log Retention:** Truy cập **CloudWatch Logs**, chọn từng **Log Group**, vào **Actions** $\rightarrow$ **Edit retention setting** và điều chỉnh thời gian lưu trữ về mức **7 days** (hoặc **14 days** cho môi trường dev/test).
* **Bẫy 2 – In quá nhiều `console.log()` trong vòng lặp:** Thói quen dump toàn bộ payload JSON lớn hoặc đặt lệnh ghi log bên trong vòng lặp `for`/`map` khi xử lý hàng trăm bản ghi từ **Amazon SQS** hoặc **DynamoDB Streams** làm tăng vọt chi phí **Data Ingestion** (tính theo từng GB, đắt hơn nhiều so với phí lưu trữ).
* **Cách tối ưu dữ liệu Log:** Chỉ ghi nhận các trường định danh quan trọng (`requestId`, `orderId`, mã lỗi) và sử dụng biến môi trường `LOG_LEVEL` (giữ ở mức `INFO` hoặc `ERROR` khi vận hành bình thường, chỉ bật `DEBUG` khi cần điều tra sự cố).
* **Bẫy 3 – Bỏ quên hệ thống chạy ngầm mà không cài cảnh báo:** Khi xảy ra lỗi vòng lặp vô hạn (ví dụ Lambda đọc tin nhắn từ SQS bị lỗi, đẩy ngược lại queue và retry hàng nghìn lần mỗi phút), hệ thống sẽ tiêu tốn tài nguyên liên tục mà lập trình viên không hay biết.
* **Thiết lập giám sát chủ động:** Tạo **CloudWatch Alarm** theo dõi chỉ số `Errors` hoặc `Throttles` của hàm Lambda với ngưỡng cảnh báo (ví dụ `Errors >= 5` trong vòng 5 phút) và kết nối với **Amazon SNS** để gửi email thông báo tức thì.

Việc kết hợp điều chỉnh **Log Retention**, kiểm soát **Data Ingestion** thông qua biến `LOG_LEVEL` và cấu hình **CloudWatch Alarm + Amazon SNS** giúp hệ thống Serverless vận hành minh bạch, dễ truy vết lỗi và kiểm soát chặt chẽ chi phí AWS hàng tháng[cite: 5].

## Hình ảnh minh họa

![Minh họa Blog 4 - 3 bẫy cấu hình ngầm trên Amazon CloudWatch](/images/3-BlogsPosted/blog4.png)

## Link bài viết

[Đọc bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348781605886798/?rdid=qgEds4WGScBajQW7#)

## Tài liệu tham khảo

* [Amazon CloudWatch Logs User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
* [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
* [AWS Cloud Journey](https://cloudjourney.awsstudygroup.com/)

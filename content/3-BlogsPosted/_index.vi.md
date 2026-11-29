---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

###  [Blog 1 - AMAZON RDS VÀ AMAZON DYNAMODB – SỰ KHÁC BIỆT GIỮA SQL VÀ NOSQL TRÊN AWS](3.1-Blog1/)
Bài viết trên blog này cung cấp cái nhìn tổng quan về Amazon RDS và Amazon DynamoDB, tập trung so sánh các mô hình cơ sở dữ liệu SQL và NoSQL trên AWS. Bài viết đề cập đến những khác biệt chính về cấu trúc dữ liệu, phương thức truy vấn, khả năng mở rộng và các trường hợp sử dụng thực tế, qua đó giúp người mới bắt đầu chọn được dịch vụ cơ sở dữ liệu phù hợp nhất với nhu cầu ứng dụng của mình.

###  [Blog 2 - AWS LAMBDA LÀ GÌ? TÌM HIỂU SERVERLESS COMPUTING TRÊN AWS](3.2-Blog2/)
Bài viết này cung cấp cái nhìn tổng quan về AWS Lambda và mô hình điện toán không máy chủ (Serverless), giúp người đọc hiểu cách thực thi mã nguồn mà không cần trực tiếp quản lý máy chủ. Nội dung tập trung vào các thành phần cốt lõi của Lambda, cơ chế vận hành dựa trên sự kiện (event-driven), khả năng tự động mở rộng quy mô và các lợi ích tối ưu hóa chi phí. Ngoài ra, bài viết còn khám phá các trường hợp sử dụng thực tế, minh họa cách kết hợp AWS Lambda với Amazon API Gateway và Amazon DynamoDB để xây dựng các ứng dụng không máy chủ trên nền tảng AWS.

###  [Blog 3 - AMAZON CLOUDWATCH LÀ GÌ? GIÁM SÁT TÀI NGUYÊN VÀ ỨNG DỤNG TRÊN AWS](3.3-Blog3/)
Bài viết cung cấp cái nhìn tổng quan về Amazon CloudWatch, một dịch vụ giám sát tài nguyên và ứng dụng trên nền tảng AWS, giúp người đọc hiểu cách theo dõi hiệu suất, thu thập nhật ký hoạt động và phát hiện sự cố trong hệ thống. Nội dung tập trung giới thiệu các thành phần chính như CloudWatch Metrics, Logs, Alarms và Dashboards, cùng với cơ chế thu thập dữ liệu và cảnh báo tự động. Ngoài ra, bài viết còn minh họa cách sử dụng Amazon CloudWatch để giám sát AWS Lambda, hỗ trợ xử lý lỗi và tối ưu hiệu quả vận hành các ứng dụng Serverless trên AWS.

###  [Blog 4 - 3 BẪY CẤU HÌNH NGẦM TRÊN AMAZON CLOUDWATCH KHIẾN BILL AWS TĂNG VỌT CUỐI THÁNG](3.4-Blog4/)
Bài viết chỉ ra 3 lỗi cấu hình mặc định phổ biến trên Amazon CloudWatch dễ làm phát sinh chi phí ngoài ý muốn khi vận hành các ứng dụng Serverless như AWS Lambda và API Gateway trên tài khoản AWS Free Tier. Nội dung phân tích nguyên nhân tăng chi phí lưu trữ log, chi phí thu thập dữ liệu (Data Ingestion) và rủi ro vòng lặp lỗi vô hạn, đồng thời hướng dẫn tối ưu bằng Log Retention, biến môi trường `LOG_LEVEL` và CloudWatch Alarm kết hợp Amazon SNS.
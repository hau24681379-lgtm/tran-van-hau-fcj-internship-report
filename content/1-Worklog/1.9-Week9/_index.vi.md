---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: "<b> 1.9. </b>"
---

**Thời gian:** 16/11 – 20/11/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 9

Triển khai thực tế các thành phần hạ tầng AWS đã thiết kế cho FLASHRUSH (DynamoDB, SQS/DLQ, IAM) và phối hợp cấu hình tầng phân phối S3/CloudFront.

Phát triển và hoàn thiện các chức năng ứng dụng được phân công gồm F01, F02 và F05 Admin Dashboard dùng dữ liệu thật.

Biên soạn nội dung hướng dẫn chi tiết và chụp ảnh minh họa thao tác từng bước trên AWS Console vào mục Workshop của Hugo.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Triển khai thực tế các bảng DynamoDB, hàng đợi SQS, Dead-Letter Queue và gắn các IAM Execution Role đã thiết kế trên AWS. | 16/11/2026 | 16/11/2026 | https://000017.awsfcaj.com/, https://000004.awsfcaj.com/, https://cloudjourney.awsfcaj.com/ |
| 3 | Phối hợp cấu hình S3 Private Bucket, thiết lập Origin Access Control, phân phối giao diện qua CloudFront HTTPS và kiểm tra cache. | 17/11/2026 | 17/11/2026 | https://000009.awsfcaj.com/, https://000020.awsfcaj.com/ |
| 4 | Triển khai chức năng F01 quản lý nhiều chiến dịch Flash Sale, lựa chọn khung thời gian mở bán và chuẩn bị dữ liệu chiến dịch. | 18/11/2026 | 18/11/2026 | https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git |
| 5 | Phát triển chức năng F02 hiển thị countdown và trạng thái bán hàng từ backend; sửa lỗi từ chối bán hàng sắp tới và phát triển F05 Admin Dashboard dùng dữ liệu thật. | 19/11/2026 | 19/11/2026 | https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git |
| 6 | Chụp ảnh minh họa từng bước cấu hình hạ tầng và biên soạn nội dung hướng dẫn thực hành vào thư mục Workshop trên Hugo. | 20/11/2026 | 20/11/2026 | https://workshop-sample.awsfcaj.com/ |

## Kết quả đạt được trong tuần 9

Triển khai thành công hạ tầng dữ liệu, hàng đợi và phân quyền cho FLASHRUSH trên AWS: khởi tạo hai bảng DynamoDB Products và Orders, thiết lập SQS Main Queue liên kết DLQ cùng cơ chế ReportBatchItemFailures và áp dụng hai IAM Role theo chuẩn đặc quyền tối thiểu.

Phối hợp cấu hình hoàn chỉnh tầng phân phối Frontend: thiết lập S3 Private Bucket chặn truy cập công khai trực tiếp, kết nối CloudFront Origin Access Control (OAC) qua HTTPS, kiểm tra cơ chế cache, invalidation và định tuyến các route của ứng dụng SPA.

Hoàn thiện tính năng F01 – Quản lý nhiều chiến dịch Flash Sale: cho phép lựa chọn đúng khung thời gian bán hàng và chuẩn bị dữ liệu chiến dịch đồng bộ giữa backend và giao diện.

Hoàn thiện tính năng F02 – Countdown và trạng thái bán hàng từ backend: đồng bộ bộ đếm ngược và trạng thái phiên mở bán trực tiếp từ API, đồng thời xử lý triệt để lỗi từ chối bán hàng đối với các phiên sắp diễn ra.

Phát triển tính năng F05 – Admin Dashboard dùng dữ liệu thật: chuyển toàn bộ giao diện quản trị sang kết nối và hiển thị dữ liệu thực tế từ hệ thống thay cho dữ liệu mô phỏng ban đầu.

Chụp ảnh minh họa trực quan các bước cấu hình trên AWS Console và biên soạn nội dung hướng dẫn vào mục Workshop của Hugo.

## Khó khăn cần khắc phục trong tuần 9

Lỗi xử lý trạng thái và từ chối đơn hàng đối với chiến dịch sắp mở bán ở tính năng F02: Khi đồng bộ thời gian giữa backend và frontend xảy ra sai lệch điều kiện kiểm tra trạng thái phiên bán hàng. Hướng khắc phục: Chuẩn hóa mốc thời gian trả về từ backend, cập nhật lại logic kiểm tra trạng thái chiến dịch và kiểm thử kỹ các mốc trước, trong và sau giờ mở bán.

Lỗi từ chối truy cập và định tuyến đường dẫn con khi cấu hình S3 Private Bucket qua CloudFront OAC: Hướng khắc phục: Cập nhật đúng S3 Bucket Policy cho phép duy nhất CloudFront Distribution đọc đối tượng, kết hợp cấu hình định tuyến SPA và thực hiện cache invalidation sau mỗi lần cập nhật bản build.


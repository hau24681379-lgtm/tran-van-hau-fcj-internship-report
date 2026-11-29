---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: "<b> 1.6. </b>"
---

**Thời gian:** 26/10 – 30/10/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 6

Làm chủ các dịch vụ tích hợp ứng dụng với hàng đợi nhắn tin Amazon SQS và hệ thống thông báo SNS.

Hiểu rõ cơ chế định tuyến sự kiện với Amazon EventBridge và điều phối quy trình với AWS Step Functions.

Thực hành xây dựng kiến trúc hướng sự kiện chịu tải cao.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu dịch vụ hàng đợi Amazon SQS, hàng đợi thư chết và cơ chế phát thông báo đa kênh Amazon SNS. | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Nghiên cứu dịch vụ định tuyến sự kiện Amazon EventBridge, quy tắc lọc sự kiện và lập lịch tác vụ tự động. | 27/10/2026 | 27/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | Tìm hiểu dịch vụ điều phối quy trình AWS Step Functions, thiết kế máy trạng thái và cơ chế tự động thử lại khi lỗi. | 28/10/2026 | 28/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Thực hành xây dựng kiến trúc hướng sự kiện xử lý bất đồng bộ từ API qua hàng đợi SQS tới Lambda Worker. | 29/10/2026 | 29/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Mô phỏng tình huống lỗi xử lý bản tin để kiểm thử cơ chế cô lập sang hàng đợi thư chết và khôi phục an toàn. | 30/10/2026 | 30/10/2026 | https://cloudjourney.awsfcaj.com/ |

## Kết quả đạt được trong tuần 6

Hiểu rõ vai trò cốt lõi của tầng tích hợp ứng dụng trong việc tách rời các thành phần hệ thống phân tán, giúp ứng dụng hoạt động bền bỉ ngay cả khi lưu lượng tăng đột biến.

Thành thạo cấu hình Amazon SQS kết hợp Dead-Letter Queue: thiết lập chuẩn xác thời gian ẩn bản tin, kích hoạt cơ chế chờ dài để giảm yêu cầu rỗng và cấu hình ngưỡng thử lại để tự động cách ly bản tin lỗi.

Phân biệt rõ bài toán ứng dụng giữa Amazon SNS và Amazon EventBridge trong việc phát tán thông báo và định tuyến sự kiện dựa trên nội dung dữ liệu.

Nắm vững cách xây dựng luồng nghiệp vụ phức tạp bằng AWS Step Functions với khả năng trực quan hóa trạng thái từng bước và xử lý hoàn tác giao dịch.

Hoàn thiện bài thực hành kiến trúc hướng sự kiện khép kín, chứng minh khả năng hấp thụ đột biến lưu lượng qua hàng đợi mà không làm quá tải tầng xử lý phía sau.

## Khó khăn cần khắc phục trong tuần 6

Bản tin trên Amazon SQS bị xử lý trùng lặp do cấu hình thời gian ẩn chưa phù hợp: Khi thời gian ẩn bản tin ngắn hơn thời gian xử lý thực tế của hàm Lambda, bản tin xuất hiện trở lại hàng đợi và bị xử lý lần hai. Hướng khắc phục: Đặt thời gian ẩn bản tin của SQS lớn gấp 3–6 lần thời gian giới hạn của hàm Lambda và thiết kế cơ chế kiểm tra tính lũy đẳng ở tầng lưu trữ.

Bản tin bị lỗi định dạng gây vòng lặp thử lại liên tục trên SQS: Một bản tin hỏng nếu không được cách ly sẽ bị nhận lại vô hạn, làm lãng phí lượt thực thi. Hướng khắc phục: Thiết lập Redrive Policy gắn với Dead-Letter Queue để tự động chuyển bản tin lỗi sang hàng đợi cách ly sau số lần thử lại quy định.


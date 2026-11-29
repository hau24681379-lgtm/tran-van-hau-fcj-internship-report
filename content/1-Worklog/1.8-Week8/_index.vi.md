---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: "<b> 1.8. </b>"
---

**Thời gian:** 09/11 – 13/11/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 8

Bắt đầu triển khai dự án Workshop nhóm FLASHRUSH: Chốt đề tài FLASHRUSH – Hệ thống Flash Sale Serverless trên AWS và hoàn thiện thiết kế kiến trúc hệ thống cùng nhóm.

Đảm nhận thiết kế hạ tầng cốt lõi phía Backend gồm mô hình dữ liệu Amazon DynamoDB, hệ thống hàng đợi Amazon SQS & DLQ và phân quyền bảo mật AWS IAM.

Khởi tạo bộ khung trang tài liệu Workshop và Worklog trên nền tảng Hugo, đồng bộ kho mã nguồn dự án nhóm.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Thảo luận cùng nhóm chốt phạm vi đề tài FLASHRUSH, luồng truy cập CloudFront/S3, luồng đặt hàng bất đồng bộ và hợp đồng API. | 09/11/2026 | 09/11/2026 | https://cloudjourney.awsfcaj.com/, https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git |
| 3 | Thiết kế mô hình dữ liệu DynamoDB cho hai bảng Products và Orders, xác định khóa phân vùng, chế độ thanh toán và giao thức cập nhật tồn kho nguyên tử. | 10/11/2026 | 10/11/2026 | https://000017.awsfcaj.com/, https://cloudjourney.awsfcaj.com/ |
| 4 | Thiết kế hàng đợi xử lý đơn hàng SQS, Dead-Letter Queue, chính sách chuyển tiếp bản tin lỗi và cấu hình kích hoạt Lambda Worker. | 11/11/2026 | 11/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Thiết kế hai IAM Execution Role tách biệt cho tầng API và tầng Worker theo nguyên tắc đặc quyền tối thiểu. | 12/11/2026 | 12/11/2026 | https://000004.awsfcaj.com/, https://cloudjourney.awsfcaj.com/ |
| 6 | Khởi tạo khung trang tài liệu Hugo, chuẩn hóa cấu trúc thư mục Proposal, Workshop và Worklog, kiểm thử hiển thị cục bộ. | 13/11/2026 | 13/11/2026 | https://github.com/thienluhoan/fcj-workshop-template, https://workshop-sample.awsfcaj.com/ |

## Kết quả đạt được trong tuần 8

Khởi động chính thức dự án Workshop FLASHRUSH cùng nhóm: thống nhất kiến trúc toàn trình từ CloudFront/S3 -> API Gateway -> Lambda API -> SQS -> Lambda Worker -> DynamoDB cùng hệ thống giám sát CloudWatch/SNS; thống nhất hợp đồng API với phản hồi 202 Accepted, cơ chế idempotency và quy tắc tra cứu đơn bằng token.

Hoàn thiện bản thiết kế Amazon DynamoDB cho hai bảng Products và Orders: xác định khóa phân vùng productId và orderId, chế độ PAY_PER_REQUEST, mã hóa SSE, thiết kế ghi đơn có điều kiện và transaction cập nhật tồn kho chuyển trạng thái PENDING sang CONFIRMED hoặc OUT_OF_STOCK nhằm chống bán vượt tồn kho.

Hoàn thiện thiết kế Amazon SQS và DLQ: xác định thông số visibility timeout, thời gian lưu giữ bản tin, ngưỡng maxReceiveCount, RedriveAllowPolicy và cơ chế kết nối với Lambda Worker qua event-source mapping với batch size bằng 1, bật ReportBatchItemFailures và giới hạn concurrency.

Thiết kế hoàn chỉnh hai IAM Execution Role riêng biệt cho Order API và Order Worker với phạm vi quyền giới hạn chặt chẽ trên DynamoDB, SQS và CloudWatch Logs, loại bỏ hoàn toàn quyền quản trị rộng cho runtime role.

Dựng thành công bộ khung trang tài liệu Hugo và kết nối làm việc trên kho mã nguồn https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git.

## Khó khăn cần khắc phục trong tuần 8

Thống nhất lược đồ dữ liệu và trạng thái đơn hàng bất đồng bộ giữa các thành viên trong nhóm: Khi tách luồng nhận đơn qua hàng đợi SQS, cần bảo đảm giao diện tra cứu được trạng thái xử lý chính xác và không tạo trùng đơn khi người dùng gửi lại yêu cầu. Hướng khắc phục: Cùng nhóm chuẩn hóa bảng mã trạng thái đơn hàng, bổ sung khóa idempotency và quy định rõ quy tắc tra cứu đơn bằng token ngay từ giai đoạn thiết kế.

Lỗi xung đột phiên bản khi dựng trang tài liệu Hugo trên môi trường cục bộ: Hướng khắc phục: Cài đặt đúng phiên bản Hugo tương thích với template chuẩn của chương trình và hiệu chỉnh cấu hình đa ngôn ngữ.


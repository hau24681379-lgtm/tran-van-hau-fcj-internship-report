---
title: "Worklog Tuần 1"
date: 2026-09-21
weight: 1
chapter: false
pre: "<b> 1.1. </b>"
---

**Thời gian:** 21/09 – 26/09/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 1

Làm quen chương trình First Cloud AI Journey, khám phá AWS Management Console và hiểu rõ hạ tầng toàn cầu của AWS.

Hoàn thành 5 hoạt động nhận thêm Credit Free Tier và thiết lập hệ thống cảnh báo chi phí ngay từ đầu.

Khởi tạo máy chủ ảo Amazon EC2 đầu tiên và triển khai một Web Server đơn giản.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Làm quen chương trình First Cloud AI Journey, khám phá giao diện quản trị AWS Console và hạ tầng toàn cầu của AWS. | 21/09/2026 | 21/09/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Tìm hiểu cơ chế AWS Free Tier, khởi tạo tài khoản AWS đầu tiên và hoàn thành các hoạt động cơ bản để nhận thêm credit thực hành. | 22/09/2026 | 22/09/2026 | https://000001.awsfcaj.com/ |
| 4 | Thiết lập cảnh báo thanh toán và tạo ngân sách giám sát hạn mức chi tiêu hằng ngày trên AWS. | 23/09/2026 | 23/09/2026 | https://000002.awsfcaj.com/ |
| 5 | Nghiên cứu tổng quan dịch vụ điện toán Amazon EC2 và cài đặt công cụ dòng lệnh AWS CLI trên máy cá nhân. | 24/09/2026 | 24/09/2026 | https://000006.awsfcaj.com/, https://000016.awsfcaj.com/ |
| 6 | Thực hành khởi tạo máy chủ ảo EC2 thuộc gói miễn phí, kết nối từ xa và triển khai một Web Server tĩnh cơ bản. | 25/09/2026 | 25/09/2026 | https://000006.awsfcaj.com/ |
| 7 | Tham gia sự kiện Buildrathon Kickoff: Code the Future with CMC Global. | 26/09/2026 | 26/09/2026 | [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.1-event1/) |

## Kết quả đạt được trong tuần 1

Nắm vững mục tiêu, lộ trình đào tạo của chương trình First Cloud AI Journey - Workforce Bootcamp cùng quy trình làm việc, báo cáo tiến độ hằng tuần.

Hiểu rõ cấu trúc hạ tầng toàn cầu của AWS (Regions, Availability Zones, Edge Locations) và thao tác thành thạo trên giao diện AWS Management Console cũng như công cụ dòng lệnh AWS CLI.

Tạo tài khoản AWS chuẩn quy trình, kích hoạt thành công gói AWS Free Tier và hoàn tất đủ 5 hoạt động trải nghiệm ban đầu để nhận tối đa gói credit hỗ trợ thực hành.

Thiết lập hoàn chỉnh lá chắn kiểm soát chi phí với AWS Budgets kết hợp CloudWatch Billing Alarms gửi thông báo tự động qua email.

Khởi tạo và vận hành thành công máy chủ ảo Amazon EC2 đầu tiên, cấu hình mở cổng HTTP và triển khai hoàn chỉnh một trang Web Server tĩnh hoạt động ổn định.

## Khó khăn cần khắc phục trong tuần 1

Bỡ ngỡ với hệ sinh thái dịch vụ và phân vùng Region trên AWS Console: Giao diện quản trị có nhiều dịch vụ và tách biệt tài nguyên theo từng vùng địa lý nên dễ thao tác nhầm Region. Hướng khắc phục: Hình thành thói quen kiểm tra cố định Region đang chọn ở thanh điều hướng trên cùng trước khi tạo tài nguyên và ghim các dịch vụ thường dùng lên thanh Favorites.

Lo ngại phát sinh chi phí ngoài gói Free Tier khi mới bắt đầu: Chưa quen với các thông số giới hạn giờ chạy và dung lượng lưu trữ miễn phí. Hướng khắc phục: Thiết lập ngay AWS Budgets cảnh báo từ mức $0.01 và kiểm tra kỹ nhãn Free tier eligible ở mọi bước cấu hình.

Lỗi không truy cập được Web Server qua địa chỉ Public IP của EC2: Sau khi cài đặt dịch vụ web trên máy chủ ảo, trình duyệt báo quá thời gian kết nối. Hướng khắc phục: Rà soát lại Inbound Rules của Security Group gắn với EC2 và bổ sung quy tắc mở cổng HTTP cho lưu lượng truy cập từ bên ngoài.


### Sự kiện đã tham gia trong tuần

- 26/09/2026: Tham gia **Buildrathon Kickoff: Code the Future with CMC Global**; [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.1-event1/).

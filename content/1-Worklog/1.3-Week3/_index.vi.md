---
title: "Worklog Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: "<b> 1.3. </b>"
---

**Thời gian:** 05/10 – 09/10/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 3

Hiểu sâu kiến trúc mạng ảo Amazon VPC, quy hoạch dải IP, phân chia mạng con và bảng định tuyến.

Cấu hình đúng các lớp tường lửa mạng cùng các cổng kết nối Internet.

Thực hành xây dựng hoàn chỉnh kiến trúc mạng nhiều tầng bảo mật cao.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Nghiên cứu kiến trúc mạng ảo Amazon VPC, cách quy hoạch dải địa chỉ IP và phân chia mạng con trên nhiều vùng sẵn sàng. | 05/10/2026 | 05/10/2026 | https://000005.awsfcaj.com/ |
| 3 | Thực hành cấu hình định tuyến mạng, gắn cổng Internet Gateway cho mạng công khai và triển khai NAT Gateway cho mạng riêng tư. | 06/10/2026 | 06/10/2026 | https://000005.awsfcaj.com/ |
| 4 | Phân tích chuyên sâu cơ chế tường lửa hai lớp giữa Security Group và Network ACL trong bảo vệ lưu lượng mạng. | 07/10/2026 | 07/10/2026 | https://000019.awsfcaj.com/ |
| 5 | Thực hành thiết kế và triển khai kiến trúc mạng nhiều tầng tách biệt rõ tầng giao diện, tầng ứng dụng và tầng dữ liệu.<br>Tham gia sự kiện AWS for Software & Financial Services Companies Day. | 08/10/2026 | 08/10/2026 | https://000019.awsfcaj.com/; [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.4-event4/) |
| 6 | Kiểm thử thông mạng giữa các tầng, xác minh tính cô lập của cơ sở dữ liệu và thu hồi NAT Gateway để tránh cước phát sinh. | 09/10/2026 | 09/10/2026 | https://000001.awsfcaj.com/vi/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/ |

## Kết quả đạt được trong tuần 3

Tự quy hoạch dải địa chỉ IP và thiết kế hoàn chỉnh một Custom Amazon VPC trải rộng trên 2 Availability Zones, đảm bảo tính sẵn sàng cao và khả năng chịu lỗi hạ tầng.

Cấu hình chính xác các bảng định tuyến kết hợp Internet Gateway và NAT Gateway, cho phép máy chủ trong Private Subnet tải bản cập nhật từ Internet mà vẫn ẩn hoàn toàn địa chỉ IP khỏi bên ngoài.

Nắm vững cách kết hợp phòng thủ nhiều lớp giữa Security Group và Network ACL để kiểm soát chặt chẽ luồng dữ liệu vào ra.

Triển khai thành công bài thực hành kiến trúc mạng nhiều tầng gồm Web Tier, Application Tier và Database Tier, xác nhận tầng cơ sở dữ liệu được cô lập hoàn toàn khỏi truy cập trực tiếp từ Internet.

Nắm rõ các tài nguyên tính phí theo giờ và thực hiện thu hồi ngay sau khi hoàn tất kiểm thử.

## Khó khăn cần khắc phục trong tuần 3

Máy chủ trong Private Subnet không truy cập được Internet để cập nhật gói cài đặt: Dù đã gắn Internet Gateway cho VPC, các máy chủ ở tầng ứng dụng nội bộ vẫn bị ngắt kết nối ra ngoài. Hướng khắc phục: Triển khai NAT Gateway đặt tại Public Subnet và cập nhật Private Route Table điều hướng lưu lượng ra ngoài qua NAT Gateway.

Gói tin phản hồi bị chặn khi tùy chỉnh quy tắc trên Network ACL: Do tính chất Stateless của NACL nên khi chỉ mở cổng chiều đi sẽ làm rớt gói tin phản hồi. Hướng khắc phục: Bổ sung quy tắc cho phép dải cổng tạm thời Ephemeral Ports trên cả chiều Inbound và Outbound của NACL.

Chi phí duy trì NAT Gateway tính theo giờ dễ làm hao hụt nhanh gói Credit: Hướng khắc phục: Đưa thao tác xóa NAT Gateway và giải phóng địa chỉ Elastic IP vào bước bắt buộc cuối mỗi buổi thực hành.


### Sự kiện đã tham gia trong tuần

- 08/10/2026: Tham gia **AWS for Software & Financial Services Companies Day**; [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.4-event4/).

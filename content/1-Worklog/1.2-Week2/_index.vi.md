---
title: "Worklog Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: "<b> 1.2. </b>"
---

**Thời gian:** 28/09 – 02/10/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 2

Nắm vững các dịch vụ lưu trữ cốt lõi trên AWS gồm Amazon S3 và Amazon EBS.

Triển khai và quản trị cơ sở dữ liệu quan hệ trên đám mây với Amazon RDS.

Thực hành xây dựng hệ thống tải lên và quản lý tệp tin kết hợp S3 và RDS.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu dịch vụ lưu trữ đối tượng Amazon S3, các lớp lưu trữ, quản lý phiên bản và chính sách vòng đời dữ liệu. | 28/09/2026 | 28/09/2026 | https://000009.awsfcaj.com/ |
| 3 | Nghiên cứu lưu trữ khối Amazon EBS, thao tác gắn ổ đĩa cho máy chủ ảo, tạo bản sao lưu và mở rộng dung lượng.<br>Tham gia sự kiện AWS Cloud Day and AI Day Hanoi – Watch Party Ho Chi Minh City. | 29/09/2026 | 29/09/2026 | https://cloudjourney.awsfcaj.com/; [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.3-event3/) |
| 4 | Tìm hiểu kiến trúc cơ sở dữ liệu quan hệ Amazon RDS, cơ chế dự phòng đa vùng và sao lưu tự động. | 30/09/2026 | 30/09/2026 | https://000010.awsfcaj.com/ |
| 5 | Khởi tạo cơ sở dữ liệu Amazon RDS thuộc gói miễn phí, kết nối từ máy chủ EC2 và kiểm thử thao tác dữ liệu. | 01/10/2026 | 01/10/2026 | https://000010.awsfcaj.com/ |
| 6 | Thực hành xây dựng ứng dụng web cho phép tải tệp lên Amazon S3 và lưu trữ thông tin mô tả tệp vào Amazon RDS.<br>Tham gia sự kiện Fireside Chat with Dr. Werner. | 02/10/2026 | 02/10/2026 | https://000009.awsfcaj.com/, https://000010.awsfcaj.com/; [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.2-event2/) |

## Kết quả đạt được trong tuần 2

Làm chủ cách quản trị dữ liệu trên Amazon S3: tạo Bucket chuẩn bảo mật, thiết lập Lifecycle Rules tự động chuyển các tệp ít truy cập sang lớp lưu trữ tiết kiệm chi phí và tự động dọn dẹp phiên bản cũ.

Thành thạo thao tác quản lý ổ đĩa Amazon EBS: gắn và tháo Volume cho EC2, tạo EBS Snapshot định kỳ để bảo toàn dữ liệu và mở rộng dung lượng phân vùng đĩa trực tiếp.

Khởi tạo và vận hành thành công cơ sở dữ liệu quan hệ Amazon RDS, hiểu rõ cơ chế dự phòng tự động Multi-AZ, tăng tải đọc với Read Replicas và quy trình khôi phục dữ liệu từ Snapshot.

Xây dựng hoàn chỉnh bài thực hành hệ thống Upload File tích hợp EC2 + S3 + RDS: tách bạch phần lưu trữ tệp vật lý sang S3 và phần siêu dữ liệu sang RDS để tối ưu hiệu năng truy vấn.

Thu hồi đầy đủ tài nguyên bài lab sau khi kiểm thử để bảo toàn ngân sách credit.

## Khó khăn cần khắc phục trong tuần 2

Lỗi kết nối từ ứng dụng trên EC2 tới cơ sở dữ liệu Amazon RDS: Ứng dụng không thể thiết lập phiên làm việc với cơ sở dữ liệu dù đã nhập đúng Endpoint và mật khẩu. Hướng khắc phục: Cấu hình Inbound Rule trên Security Group của RDS để cho phép lưu lượng cổng cơ sở dữ liệu đi vào từ chính Security Group ID của EC2 thay vì mở rộng dải IP công cộng.

Hệ điều hành bên trong EC2 chưa nhận diện dung lượng mới sau khi mở rộng EBS Volume: Khi tăng kích thước ổ đĩa trên Console, hệ điều hành vẫn báo dung lượng cũ. Hướng khắc phục: Thực hiện thêm bước mở rộng phân vùng và hệ thống tệp bên trong máy chủ Linux.

Rủi ro lộ dữ liệu khi cho phép tải tệp trực tiếp lên Amazon S3: Nếu mở quyền truy cập công khai cho S3 Bucket sẽ vi phạm nguyên tắc bảo mật. Hướng khắc phục: Giữ S3 Bucket ở trạng thái Private hoàn toàn, gắn IAM Role cho EC2 để tương tác với S3 và sử dụng cơ chế Pre-signed URL khi cần chia sẻ tệp tạm thời.


### Sự kiện đã tham gia trong tuần

- 02/10/2026: Tham gia **Fireside Chat with Dr. Werner**; [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.2-event2/).

- 29/09/2026: Tham gia **AWS Cloud Day and AI Day Hanoi – Watch Party Ho Chi Minh City**; [Bài thu hoạch sự kiện](/vi/4-eventparticipated/4.3-event3/).

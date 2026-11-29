---
title: "Worklog Tuần 7"
date: 2026-11-02
weight: 7
chapter: false
pre: "<b> 1.7. </b>"
---

**Thời gian:** 02/11 – 06/11/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 7

Nắm vững kiến thức nền tảng về Container với Docker, Amazon ECS và Amazon ECR.

Thiết lập hệ thống giám sát và ghi nhật ký toàn diện với Amazon CloudWatch, AWS CloudTrail và AWS X-Ray.

Tìm hiểu Infrastructure as Code với AWS CloudFormation và thống nhất đề tài dự án Workshop.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu cơ bản về đóng gói ứng dụng Container với Docker, lưu trữ image trên Amazon ECR và điều phối bằng Amazon ECS. | 02/11/2026 | 02/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Thực hành giám sát và ghi log với Amazon CloudWatch, thiết lập thời hạn lưu trữ log và truy vấn phân tích sự cố. | 03/11/2026 | 03/11/2026 | https://000014.awsfcaj.com/ |
| 4 | Nghiên cứu ghi nhật ký kiểm toán bảo mật với AWS CloudTrail và truy vết phân tán qua các dịch vụ bằng AWS X-Ray. | 04/11/2026 | 04/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Tìm hiểu triển khai hạ tầng dạng mã với AWS CloudFormation, cấu trúc tệp mẫu và vòng đời quản lý Stack. | 05/11/2026 | 05/11/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Tổng kết giai đoạn học dịch vụ cùng Mentor, chốt đề tài dự án cuối khóa và định hướng xây dựng tài liệu Workshop. | 06/11/2026 | 06/11/2026 | https://workshop-sample.awsfcaj.com/ |

## Kết quả đạt được trong tuần 7

Hiểu rõ quy trình đóng gói ứng dụng thành Docker Container, đẩy image lên Amazon ECR và triển khai phi máy chủ trên Amazon ECS Fargate, phân biệt được ưu nhược điểm giữa Container và Serverless Functions.

Thiết lập hoàn chỉnh hệ thống Giám sát & Ghi log toàn diện: kết hợp Amazon CloudWatch, AWS CloudTrail và AWS X-Ray để theo dõi hiệu năng, kiểm toán lịch sử thao tác và truy vết độ trễ từng mắt xích.

Nhận diện và phòng tránh triệt để các bẫy chi phí trên CloudWatch thông qua việc giới hạn thời gian lưu trữ log, kiểm soát mức độ chi tiết nhật ký và đặt cảnh báo lỗi tự động.

Nắm vững tư duy Infrastructure as Code với AWS CloudFormation, biết cách đọc hiểu template và triển khai đồng bộ tài nguyên.

Hoàn tất toàn bộ khối kiến thức dịch vụ theo lộ trình AWS Free Tier, sẵn sàng bước vào giai đoạn bắt đầu làm Workshop thực tế ở Tuần 8.

## Khó khăn cần khắc phục trong tuần 7

Nguy cơ tăng chi phí ngầm từ các cấu hình mặc định trên Amazon CloudWatch: Các nhóm log tự động tạo ra thường lưu trữ vĩnh viễn và việc ghi quá nhiều log chi tiết trong các vòng lặp dễ làm tăng dung lượng dữ liệu nạp vào. Hướng khắc phục: Chủ động đặt Log Retention Policy ngắn ngày cho toàn bộ Log Groups, điều tiết mức log qua biến môi trường và tạo cảnh báo lỗi qua Amazon SNS.

Khó khoanh vùng độ trễ khi yêu cầu đi qua nhiều dịch vụ Serverless nối tiếp nhau: Việc đọc từng log rời rạc của từng dịch vụ tốn nhiều thời gian đối chiếu. Hướng khắc phục: Kích hoạt Active Tracing trên AWS X-Ray để quan sát toàn cảnh bản đồ dịch vụ và xác định chính xác mắt xích gây chậm.

Lỗi hoàn tác khi triển khai CloudFormation Stack do sai thứ tự phụ thuộc tài nguyên: Hướng khắc phục: Kiểm tra chi tiết thông báo lỗi tại mục Events và sử dụng các thuộc tính ràng buộc thứ tự khởi tạo trong tệp mẫu.


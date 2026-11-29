---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: "<b> 1.5. </b>"
---

**Thời gian:** 19/10 – 23/10/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 5

Nắm vững mô hình điện toán phi máy chủ với AWS Lambda.

Thiết lập và quản trị giao diện lập trình ứng dụng với Amazon API Gateway.

Thao tác dữ liệu NoSQL trên Amazon DynamoDB và thực hành xây dựng Backend REST API hoàn chỉnh.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu mô hình điện toán Serverless với AWS Lambda, cơ chế kích hoạt sự kiện và phân quyền thực thi. | 19/10/2026 | 19/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 3 | Nghiên cứu cơ sở dữ liệu NoSQL Amazon DynamoDB, thiết kế khóa chính, ghi dữ liệu có điều kiện và truy vấn qua SDK. | 20/10/2026 | 20/10/2026 | https://000017.awsfcaj.com/ |
| 4 | Tìm hiểu Amazon API Gateway, cách định nghĩa tài nguyên, phương thức HTTP và tích hợp chuyển tiếp tới Lambda. | 21/10/2026 | 21/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 5 | Thực hành xây dựng Backend REST API hoàn chỉnh kết hợp API Gateway, AWS Lambda và Amazon DynamoDB. | 22/10/2026 | 22/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Kiểm thử toàn bộ các điểm cuối API, kiểm tra xử lý mã lỗi HTTP và tối ưu thời gian phản hồi của hàm Lambda. | 23/10/2026 | 23/10/2026 | https://cloudjourney.awsfcaj.com/ |

## Kết quả đạt được trong tuần 5

Nắm vững tư duy thiết kế Serverless Computing với AWS Lambda: hiểu rõ cách sự kiện kích hoạt hàm, tái sử dụng kết nối bên ngoài handler để giảm độ trễ khởi tạo và tách bạch cấu hình qua biến môi trường.

Thiết kế thành thạo bảng dữ liệu trên Amazon DynamoDB và viết mã kết nối thông qua AWS SDK, đặc biệt nắm vững kỹ thuật Conditional Writes để đảm bảo tính nguyên tử khi cập nhật dữ liệu đồng thời.

Cấu hình hoàn chỉnh Amazon API Gateway để xuất bản các RESTful API endpoints chuẩn xác, thiết lập chính sách CORS an toàn và kiểm soát lưu lượng yêu cầu.

Triển khai thành công bài thực hành Backend REST API: hệ thống tự động co giãn theo số lượng truy cập thực tế và không tốn chi phí duy trì máy chủ khi nhàn rỗi.

Kiểm thử thành công toàn bộ vòng đời dữ liệu qua các công cụ kiểm thử API với độ trễ phản hồi thấp và định dạng dữ liệu JSON chuẩn hóa.

## Khó khăn cần khắc phục trong tuần 5

Lỗi chặn truy cập chéo tên miền và lỗi phản hồi từ API Gateway: Khi gọi API từ trình duyệt hoặc trả về đối tượng không đúng cấu trúc tích hợp, hệ thống báo lỗi 502 Bad Gateway. Hướng khắc phục: Chuẩn hóa đối tượng trả về từ Lambda gồm đầy đủ mã trạng thái, tiêu đề CORS và chuỗi JSON nội dung, đồng thời bật cấu hình CORS trên API Gateway.

Tư duy thiết kế bảng NoSQL trên DynamoDB khác biệt so với cơ sở dữ liệu quan hệ: Nếu thiết kế khóa chính không sát với luồng truy vấn sẽ phải quét toàn bảng gây chậm và tốn chi phí. Hướng khắc phục: Phân tích trước toàn bộ các kịch bản truy vấn để thiết kế cặp khóa chính và chỉ mục phụ tối ưu.

Độ trễ khởi tạo lần đầu của hàm AWS Lambda: Lần gọi đầu tiên sau một khoảng thời gian nhàn rỗi có độ trễ cao hơn bình thường. Hướng khắc phục: Khởi tạo các client kết nối cơ sở dữ liệu ở phạm vi toàn cục bên ngoài hàm xử lý chính để tái sử dụng cho các lượt chạy kế tiếp.


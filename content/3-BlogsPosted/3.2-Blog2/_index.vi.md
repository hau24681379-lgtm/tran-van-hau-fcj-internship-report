---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS LAMBDA LÀ GÌ? TÌM HIỂU SERVERLESS COMPUTING TRÊN AWS

AWS Lambda là dịch vụ điện toán Serverless của Amazon Web Services (AWS), cho phép lập trình viên thực thi mã nguồn mà không cần trực tiếp quản lý máy chủ. Dịch vụ này giúp đơn giản hóa quá trình phát triển ứng dụng, tự động mở rộng tài nguyên theo nhu cầu và tối ưu chi phí dựa trên mức sử dụng thực tế.

Bài viết giới thiệu tổng quan về AWS Lambda, mô hình Serverless Computing, cách thức hoạt động và những ứng dụng thực tế khi kết hợp với các dịch vụ AWS khác.

### Các điểm chính cần nắm

- **Serverless Computing:** Mô hình điện toán đám mây giúp lập trình viên tập trung phát triển ứng dụng mà không cần quản lý hạ tầng máy chủ.
- **AWS Lambda:** Dịch vụ cho phép thực thi mã nguồn khi có sự kiện kích hoạt, hỗ trợ nhiều ngôn ngữ lập trình như Python, Node.js và Java.
- **Các thành phần chính:** Lambda Function, Runtime, Trigger, Execution Role và Event.
- **Cách thức hoạt động:** Lambda tiếp nhận sự kiện, thực thi mã nguồn và trả về kết quả hoặc tương tác với các dịch vụ AWS khác.
- **Lợi ích:** Không cần quản lý máy chủ, tự động mở rộng, tối ưu chi phí và dễ dàng tích hợp với các dịch vụ AWS.
- **Ứng dụng thực tế:** Xây dựng REST API, xử lý hình ảnh trên S3, truy xuất dữ liệu DynamoDB và tự động hóa các tác vụ.
- **Một số lưu ý:** Giới hạn thời gian thực thi, Cold Start, phân quyền IAM và giám sát bằng Amazon CloudWatch.

Một ví dụ phổ biến là xây dựng ứng dụng Serverless sử dụng **Amazon API Gateway, AWS Lambda và Amazon DynamoDB**. Khi người dùng gửi yêu cầu HTTP, API Gateway chuyển yêu cầu đến Lambda để xử lý dữ liệu, sau đó Lambda tương tác với DynamoDB và trả kết quả về cho người dùng.

### Hình ảnh minh họa

![Sơ đồ kiến trúc Serverless kết hợp Client, Amazon API Gateway, AWS Lambda và Amazon DynamoDB](/images/3-BlogsPosted/blog2.png)

### Link bài viết

[Đọc bài viết trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325088481589444/?rdid=86LxRDzW3sezLoOm#)

### Tài liệu tham khảo

- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [AWS Lambda](https://aws.amazon.com/lambda/)
- [AWS Cloud Journey](https://cloudjourney.awsfcaj.com/)

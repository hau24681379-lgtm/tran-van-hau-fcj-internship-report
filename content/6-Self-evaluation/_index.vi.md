---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong thời gian thực tập tại **chương trình AWS First Cloud Journey (FCAJ)**, tôi có cơ hội tiếp cận môi trường làm việc thực tế, học hỏi kiến thức chuyên môn và vận dụng những kiến thức đã được trang bị tại trường vào quá trình học tập, thực hành.

Trong quá trình thực tập, tôi tập trung nghiên cứu và thực hành các dịch vụ điện toán đám mây của Amazon Web Services (AWS) như EC2, IAM, VPC, S3, Lambda, API Gateway và DynamoDB thông qua tài liệu AWS Study Group. Bên cạnh đó, tôi còn tìm hiểu cách xây dựng ứng dụng Serverless, triển khai các bài thực hành và chuẩn bị Workshop cá nhân. Qua những hoạt động này, tôi từng bước nâng cao kiến thức về Cloud Computing, kỹ năng tự học, nghiên cứu tài liệu, tư duy giải quyết vấn đề và khả năng viết báo cáo kỹ thuật.

Về thái độ và tác phong làm việc, tôi luôn cố gắng tuân thủ nội quy, chủ động tìm hiểu kiến thức mới và tích cực trao đổi với các thành viên trong nhóm khi gặp khó khăn. Tuy nhiên, tôi nhận thấy bản thân vẫn còn một số hạn chế về khả năng giao tiếp và cách xử lý các vấn đề phát sinh trong quá trình thực hành.

Để nhìn nhận khách quan hơn về quá trình thực tập, tôi xin tự đánh giá bản thân dựa trên các tiêu chí sau:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, kỹ năng sử dụng công cụ, chất lượng công việc. | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu kiến thức mới, học hỏi nhanh. | ☐ | ✅ | ☐ |
| 3 | **Chủ động** | Tự tìm hiểu, nhận nhiệm vụ mà không chờ chỉ dẫn. | ☐ | ✅ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành công việc đúng hạn, đảm bảo chất lượng. | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ giờ giấc, nội quy, quy trình làm việc. | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng nhận feedback và cải thiện bản thân. | ☐ | ✅ | ☐ |
| 7 | **Giao tiếp** | Trình bày ý tưởng, báo cáo công việc rõ ràng. | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm. | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc. | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo. | ✅ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Hiệu quả công việc, sáng kiến cải tiến, ghi nhận từ team. | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung về toàn bộ quá trình thực tập. | ✅ | ☐ | ☐ |

### Đóng góp cụ thể trong FLASHRUSH và báo cáo

Trong dự án nhóm FLASHRUSH, tôi phụ trách thiết kế một phần hạ tầng AWS và tham gia phát triển, hoàn thiện các chức năng ứng dụng. Công việc tập trung vào dữ liệu sản phẩm và đơn hàng, cơ chế xử lý bất đồng bộ, phân quyền truy cập và trải nghiệm người dùng trong các đợt Flash Sale.

#### Thiết kế hạ tầng AWS

Tôi thiết kế dữ liệu cho hai bảng Products và Orders trên DynamoDB, xác định khóa truy cập và cách lưu trạng thái đơn hàng. Phần thiết kế chú trọng sử dụng ghi có điều kiện và transaction để bảo vệ tồn kho, xử lý trường hợp hết hàng và hạn chế trừ kho lặp khi yêu cầu được gửi lại.

Tôi thiết kế hàng đợi SQS/DLQ để tách bước tiếp nhận đơn khỏi bước xử lý, hỗ trợ retry và lưu các message xử lý lỗi. Đồng thời, xây dựng IAM role riêng cho API và Worker, giới hạn quyền theo nhiệm vụ của từng thành phần. Ngoài phần phụ trách chính, tôi hỗ trợ các thành viên triển khai S3, CloudFront, Cognito và dọn dẹp tài nguyên sau thực hành.

#### Phát triển chức năng ứng dụng

Tôi tham gia hoàn thiện chức năng quản lý nhiều chiến dịch Flash Sale, lựa chọn khung thời gian bán hàng và chuẩn bị dữ liệu chiến dịch. Với chức năng countdown và trạng thái bán hàng, tôi hỗ trợ lấy dữ liệu từ backend và sửa lỗi liên quan đến việc xử lý chiến dịch sắp diễn ra, giúp thông tin hiển thị phù hợp hơn với thời gian của chiến dịch.

Bên cạnh đó, tôi cải tiến dashboard quản trị, tinh chỉnh giao diện người dùng và thanh điều hướng, đồng thời dọn dẹp các nội dung mô phỏng. Trong quá trình tích hợp các thay đổi, tôi tham gia rà soát mã nguồn, xử lý xung đột và sửa các lỗi giao diện liên quan để giữ tính nhất quán giữa các phần của ứng dụng.

### Bài học và nhận xét về năng lực

Qua dự án, tôi hiểu rõ hơn về kiến trúc serverless, xử lý đơn hàng bất đồng bộ và phân quyền trên AWS. Việc hỗ trợ triển khai S3, CloudFront và Cognito giúp tôi nắm rõ hơn cách kết nối giao diện, phân phối nội dung và xác thực người dùng. Tôi cũng nhận thức rõ tầm quan trọng của bảo vệ dữ liệu, cấp quyền tối thiểu và dọn dẹp tài nguyên để kiểm soát chi phí.

Trong quá trình thực hiện, tôi rèn luyện kỹ năng đọc log, xác định nguyên nhân lỗi, sử dụng Git và phối hợp tích hợp các phần việc của nhóm. Tôi học cách trao đổi rõ phạm vi công việc, kiểm tra lại sau mỗi thay đổi và tiếp thu góp ý. Bản thân vẫn cần cải thiện khả năng trình bày vấn đề và ghi nhận kết quả kiểm thử bằng minh chứng cụ thể.

### Cần cải thiện

- **Nâng cao tính kỷ luật:** Nghiêm túc tuân thủ nội quy, xây dựng thói quen làm việc có kế hoạch và đảm bảo hoàn thành nhiệm vụ đúng tiến độ.
- **Cải thiện tư duy giải quyết vấn đề:** Rèn luyện khả năng phân tích, xác định nguyên nhân và tìm giải pháp khi gặp lỗi trong quá trình thực hành, hạn chế phụ thuộc vào sự hướng dẫn của người khác.
- **Phát triển kỹ năng giao tiếp:** Chủ động hơn trong việc trao đổi, đặt câu hỏi và trình bày ý kiến.
- **Ghi nhận kiểm thử có hệ thống:** Hoàn thiện bảng kết quả cho các ca đăng nhập, đặt hàng, phân quyền, retry và cảnh báo; gắn từng kết quả với ảnh, log hoặc mốc thời gian video. Chỉ cập nhật trạng thái đạt khi có bằng chứng tương ứng.
- **Duy trì nhật ký thực tế:** Bổ sung kết quả theo từng ngày và cập nhật các tuần còn ở trạng thái kế hoạch khi công việc hoàn tất.

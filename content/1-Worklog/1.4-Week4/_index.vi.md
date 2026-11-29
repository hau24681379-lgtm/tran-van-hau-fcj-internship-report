---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: "<b> 1.4. </b>"
---

**Thời gian:** 12/10 – 16/10/2026  
**Trạng thái:** Hoàn thành

## Mục tiêu tuần 4

Nắm vững hệ thống quản lý định danh và phân quyền truy cập AWS IAM.

Thiết lập xác thực đa yếu tố và áp dụng nguyên tắc đặc quyền tối thiểu.

Thực hành xây dựng môi trường làm việc nhiều người dùng an toàn.

## Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu kiến trúc cốt lõi của AWS IAM gồm người dùng, nhóm quyền, vai trò và cơ chế cấp quyền tạm thời. | 12/10/2026 | 12/10/2026 | https://000004.awsfcaj.com/ |
| 3 | Nghiên cứu cấu trúc JSON của chính sách phân quyền IAM và phân biệt các loại Policy trên hệ thống. | 13/10/2026 | 13/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 4 | Thực hành kích hoạt xác thực đa yếu tố cho tài khoản quản trị và thiết lập chính sách bảo mật mật khẩu. | 14/10/2026 | 14/10/2026 | https://000004.awsfcaj.com/ |
| 5 | Thực hành xây dựng môi trường nhiều người dùng an toàn phân chia theo từng vai trò công việc với quyền hạn tách biệt. | 15/10/2026 | 15/10/2026 | https://cloudjourney.awsfcaj.com/ |
| 6 | Kiểm thử giới hạn quyền bằng công cụ mô phỏng chính sách và thực hành gán IAM Role cho dịch vụ AWS. | 16/10/2026 | 16/10/2026 | https://000007.awsfcaj.com/ |

## Kết quả đạt được trong tuần 4

Hiểu sâu cơ chế đánh giá quyền hạn trong AWS IAM, phân biệt rạch ròi giữa quyền cấp cho định danh và quyền gắn trực tiếp trên tài nguyên.

Tự viết và tùy chỉnh thành thạo các chính sách phân quyền định dạng JSON theo chuẩn Least Privilege, giới hạn chặt chẽ từng hành động và tài nguyên cụ thể.

Gia cố lớp bảo vệ xác thực bằng cách kích hoạt bắt buộc MFA cho tài khoản Root và toàn bộ người dùng quản trị, kết hợp chính sách độ phức tạp mật khẩu.

Xây dựng hoàn chỉnh bài thực hành môi trường nhiều người dùng an toàn: phân nhóm người dùng theo chức năng thực tế gồm phát triển, vận hành và kiểm toán với ranh giới quyền rõ ràng.

Áp dụng thuần thục IAM Roles để cấp quyền tạm thời cho các dịch vụ AWS tương tác lẫn nhau, loại bỏ hoàn toàn rủi ro rò rỉ khóa truy cập tĩnh.

## Khó khăn cần khắc phục trong tuần 4

Lỗi từ chối truy cập do thiếu các quyền phụ thuộc khi tự viết Custom IAM Policy: Khi giới hạn chặt chẽ từng hành động, một số thao tác trên Console vẫn bị chặn vì thiếu các quyền liệt kê hoặc đọc siêu dữ liệu đi kèm. Hướng khắc phục: Sử dụng công cụ IAM Policy Simulator kết hợp phân tích thông báo lỗi của AWS STS để bổ sung đúng quyền tối thiểu còn thiếu.

Quản lý thông tin xác thực thủ công dễ gây mất an toàn: Việc dùng cặp khóa truy cập tĩnh tiềm ẩn nguy cơ lộ thông tin nếu vô tình đưa lên kho mã nguồn. Hướng khắc phục: Chuyển sang sử dụng IAM Roles gắn trực tiếp cho dịch vụ AWS để tự động cấp phát và xoay vòng chứng thực tạm thời.


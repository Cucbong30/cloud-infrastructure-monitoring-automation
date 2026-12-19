# Nhật ký AI Application – Tuần 7

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian: 05/11/2026 – 06/11/2026
- Số prompt trong nhật ký gốc: 18

## Mục đích sử dụng

Tích hợp Microsoft Entra ID, RBAC, Microsoft Graph Email Notification, AZURE01 và Docker.

## Nội dung sử dụng AI

Các prompt được tổng hợp theo nhóm công việc. Phản hồi AI và nội dung sử dụng được đối chiếu với khai báo AI tuần 7 trên GitHub.

| Prompt | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Tích hợp Microsoft SSO và phân quyền Admin, Operator, Viewer thông qua Entra ID. | Đọc App Role từ claim `roles` trong token, mặc định Viewer nếu không có role. | Tạo App Registration, cấu hình SSO và phân quyền trên Portal. |
| Sửa SSO callback từ `127.0.0.1` sang `localhost`. | Nguồn không lưu riêng phản hồi AI cho prompt này. | Yêu cầu điều chỉnh Redirect URI để kiểm tra lại đăng nhập Microsoft. |
| Thêm AZURE01 và sử dụng lại bốn failure case của tuần 6. | Map Nginx trên AZURE01 với `restart_nginx` và production playbook. Giữ pre-check, verification, cooldown và retry. | Tích hợp Cloud Target và phối hợp kiểm thử Nginx, SSH cùng Infrastructure. |
| Tích hợp gửi email bằng Microsoft Graph App-only. | Sử dụng client credentials flow và `POST /users/{GRAPH_SENDER_MAILBOX}/sendMail`. | Cấu hình generic mailbox, thông tin kết nối và gửi notification từ Portal. |
| Phân loại email theo Critical, Warning và Info. | Ánh xạ các sự kiện Service Down, Verification Failed, Retry, Remediation Success theo severity. | Tạo ba Distribution Group và áp dụng quy tắc gửi email tương ứng. |
| Kiểm tra nguyên nhân không nhận được email và hiển thị log gửi mail. | Nguồn không lưu riêng phản hồi AI cho prompt này. | Kiểm tra quá trình gửi notification và cấu hình mailbox. |
| Trình bày email notification dưới dạng bảng, highlight theo trạng thái. | Nguồn không lưu riêng phản hồi AI cho prompt này. | Yêu cầu cải thiện cách hiển thị nội dung email để dễ theo dõi. |
| Hoàn thiện Dockerfile và đóng gói Flask Portal. | Không đưa file `.env` chứa credential vào Docker Image. | Áp dụng cấu hình đóng gói Application và tách thông tin xác thực khỏi image. |
| Tổng hợp báo cáo tuần 7, hình ảnh kiểm thử và link commit. | Hỗ trợ tổ chức tài liệu theo yêu cầu. | Kiểm tra và cập nhật tài liệu trên GitHub. |

Các prompt còn lại liên quan đến khởi động, dừng Portal, kiểm tra lỗi và xác nhận tiến độ triển khai được lưu trong nhật ký gốc.

## Kiểm chứng kết quả

- Cấu hình và kiểm tra đăng nhập Entra ID.
- Kiểm tra các role Admin, Operator và Viewer.
- Tạo ba Distribution Group phục vụ Email Notification.
- Phối hợp kiểm thử Nginx và SSH trên AZURE01.
- Thu thập 27 hình ảnh kiểm thử.
- Giữ lại các Automation Job từ 49 đến 59 để đối chiếu.

## Bảo mật thông tin

Client secret, định danh Entra và địa chỉ email được che trong nhật ký công khai. Không đưa credential vào GitHub.

## Tài liệu liên quan

Link Git:
https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/main/application/docs/week07

Link Commit:
https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/c13696e4d637f098e2b3806b7f92937bf43ddf79

## Xác nhận

Sinh viên chịu trách nhiệm kiểm tra mã nguồn, cấu hình, kết quả thực nghiệm và nội dung báo cáo.

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

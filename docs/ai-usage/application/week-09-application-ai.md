# Nhật ký AI Application – Tuần 9

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian: 18/11/2026 – 20/11/2026
- Số prompt trong nhật ký gốc: 11

## Mục đích sử dụng

Xây dựng Approval Workflow, phân loại Risk Level, kiểm soát quyền phê duyệt, Approval Timeout và tích hợp Audit, Notification.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Xây dựng Approval Workflow với ba mức LOW, MEDIUM và HIGH. | Tách Approval Request khỏi Automation Job; chỉ tạo job sau khi được phê duyệt đối với action cần approval. | Áp dụng luồng phê duyệt trên Portal và kiểm tra điều kiện thực thi. |
| Phân quyền request và approve theo từng role. | Operator được request MEDIUM nhưng không được request hoặc approve HIGH. | Kiểm tra RBAC và cơ chế từ chối truy cập trái quyền. |
| Bổ sung Risk Matrix cho Restart Docker Service và Reboot Azure. | Phân loại action theo mức rủi ro và kiểm soát execution bằng approval. | Áp dụng LOW, MEDIUM và HIGH theo Risk Matrix đã thống nhất. |
| Bổ sung trạng thái Pending, Approved, Rejected và Expired. | Tách trạng thái request khỏi trạng thái execution; không gọi playbook khi request bị từ chối hoặc hết hạn. | Kiểm thử các trường hợp Approved, Rejected, Unauthorized và Timeout. |
| Giảm thời gian chờ phê duyệt xuống 5 phút. | Cấu hình Approval Timeout mặc định 5 phút. | Kiểm tra request hết hạn và xác nhận không thực thi playbook. |
| Hoàn thiện Approval Queue, Risk Label và chức năng xem chi tiết request. | Không lưu riêng phản hồi AI cho phần giao diện. | Kiểm tra giao diện và thao tác phê duyệt trên Portal. |
| Gửi email thông báo khi có yêu cầu phê duyệt. | Sử dụng Microsoft Graph, gửi Approval Requested đến Admin thay vì nhóm cảnh báo chung. | Kiểm tra email phê duyệt và thông báo kết quả. |
| Hoàn thiện Audit Log và tổng hợp báo cáo tuần 9. | Ghi nhận requester, approver, decision và final status. | Đối chiếu thông tin Approval, Job, Audit và dữ liệu Incident. |

Các prompt vận hành Portal, xử lý giao diện, kiểm tra cơ sở dữ liệu và chỉnh sửa báo cáo được lưu trong nhật ký gốc.

## Kiểm chứng kết quả

- Kiểm thử Approval Workflow trên WEB01, APP01 và AZURE01.
- Kiểm tra bốn kịch bản Approved, Rejected, Unauthorized và Timeout.
- Xác nhận request chưa được duyệt không thực thi Ansible.
- Thu thập 42 hình ảnh Portal và Outlook.
- Đối chiếu cơ sở dữ liệu để xác nhận Incident 46 đã đóng lúc 22:23 ngày 13/11.

## Xác nhận

Sinh viên trực tiếp kiểm thử các kịch bản trên môi trường lab, đối chiếu trạng thái Approval và kết quả thực thi. Sinh viên chịu trách nhiệm về mã nguồn, kết quả kiểm thử và nội dung báo cáo.

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

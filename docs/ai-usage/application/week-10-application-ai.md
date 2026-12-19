# Nhật ký AI Application – Tuần 10

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian: 27/11/2026 – 28/11/2026
- Số prompt trong nhật ký gốc: 16

## Mục đích sử dụng

Hoàn thiện Incident Management, Incident Lifecycle, Runbook Mapping và tích hợp Approval Workflow vào quá trình xử lý sự cố.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Xây dựng Database ERD và các sơ đồ thiết kế Application. | Không lưu riêng phản hồi AI cho prompt này. | Đối chiếu thiết kế với database schema và các module hiện tại. |
| Hoàn thiện Incident Lifecycle với năm trạng thái. | Auto-remediation có thể chuyển thẳng sang IN_PROGRESS. Chỉ cho phép CLOSED từ RESOLVED. | Áp dụng quy trình quản lý vòng đời Incident. |
| Tích hợp Incident với Approval Workflow tuần 9. | Sử dụng lại Risk Policy và quy trình approval hiện có. | Kiểm tra luồng LOW, MEDIUM và HIGH thông qua Incident. |
| Phân loại Container Down và Docker Service Down. | Lựa chọn remediation action dựa trên nguyên nhân sự cố và Risk Level. | Kiểm tra Action Mapping trên APP01, không đánh đồng container với Docker Service. |
| Hoàn thiện Incident Classification và Runbook Mapping cho toàn bộ target. | Xác định risk từ Runbook và áp dụng policy tương ứng. | Đối chiếu mapping của WEB01, APP01, WIN01 và AZURE01. |
| Xử lý Alert lặp lại và Incident tái phát. | Sử dụng lại Incident đang mở; tạo Incident mới nếu sự cố tái phát sau khi đã resolved. | Kiểm tra liên kết Alert với Incident và hạn chế bản ghi trùng. |
| Phân biệt Execution Failed, Verification Failed và Management Blocked. | Phân tích giai đoạn thất bại dựa trên Ansible task, không xác nhận recovery chỉ vì dịch vụ trả HTTP 403. | Đối chiếu execution log, verification và trạng thái Incident. |
| Tổng hợp báo cáo tuần 10 và xử lý góp ý của GVHD. | Hỗ trợ tổ chức nội dung và thống nhất trạng thái kiểm thử. | Đối chiếu database, hình ảnh và kết quả kiểm thử thực tế. |

Các prompt cập nhật GitHub, chỉnh sửa thông tin thành viên và vận hành Portal được lưu trong nhật ký gốc.

## Kiểm chứng kết quả

- Kiểm tra vòng đời Incident trên môi trường lab ngày 28/11.
- Đối chiếu Incident với Alert, Automation Job và Approval Request.
- Kiểm tra trạng thái OPEN, ACKNOWLEDGED, IN_PROGRESS và RESOLVED.
- Thống nhất trạng thái APPROVAL_EXPIRED của Request 11.
- Thu thập 48 hình ảnh kiểm thử.
- Giữ nguyên ghi chú đối với các hình ảnh minh chứng còn thiếu, không tạo dữ liệu thay thế.

## Xác nhận

Sinh viên trực tiếp kiểm thử, đối chiếu cơ sở dữ liệu và chịu trách nhiệm về mã nguồn, kết quả thực nghiệm và nội dung báo cáo.

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

# DG-07 – Incident State Diagram

**Đề tài:** Thiết kế và xây dựng nền tảng giám sát và tự động hóa hạ tầng Cloud phục vụ vận hành hệ thống.

**Phụ trách:** Nguyễn Thế Gia Bảo – Application / Integration

## 1. Mục đích

Mô tả vòng đời Incident từ khi phát hiện sự cố đến khi xác nhận phục hồi và đóng sự cố, đảm bảo khả năng kiểm soát và truy vết quá trình xử lý.

## 2. Incident State Diagram

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> ACKNOWLEDGED: Tiếp nhận sự cố
    OPEN --> IN_PROGRESS: Bắt đầu remediation
    ACKNOWLEDGED --> IN_PROGRESS: Bắt đầu remediation
    IN_PROGRESS --> IN_PROGRESS: Retry
    IN_PROGRESS --> OPEN: Chưa phục hồi và chưa acknowledge
    IN_PROGRESS --> ACKNOWLEDGED: Chưa phục hồi nhưng đã acknowledge
    OPEN --> RESOLVED: Xác nhận phục hồi
    ACKNOWLEDGED --> RESOLVED: Xác nhận phục hồi
    IN_PROGRESS --> RESOLVED: Xác nhận phục hồi
    RESOLVED --> CLOSED: Xác nhận đóng sự cố
    CLOSED --> [*]
```

## 3. Các trạng thái Incident

| Trạng thái | Ý nghĩa |
|---|---|
| OPEN | Sự cố được ghi nhận. |
| ACKNOWLEDGED | Người vận hành đã tiếp nhận sự cố. |
| IN_PROGRESS | Remediation đang được thực hiện. |
| RESOLVED | Dịch vụ đã được xác nhận phục hồi. |
| CLOSED | Người có quyền đã xác nhận kết thúc sự cố. |

## 4. Điều kiện chuyển trạng thái

| Trạng thái hiện tại | Điều kiện | Trạng thái tiếp theo |
|---|---|---|
| OPEN | Admin hoặc Operator tiếp nhận | ACKNOWLEDGED |
| OPEN, ACKNOWLEDGED | Bắt đầu remediation | IN_PROGRESS |
| IN_PROGRESS | Thực hiện retry | IN_PROGRESS |
| IN_PROGRESS | Xử lý kết thúc nhưng chưa phục hồi | OPEN hoặc ACKNOWLEDGED |
| OPEN, ACKNOWLEDGED, IN_PROGRESS | Xác nhận dịch vụ đã phục hồi | RESOLVED |
| RESOLVED | Admin hoặc Operator xác nhận đóng | CLOSED |

## 5. Xử lý kết quả remediation

| Kết quả | Cách xử lý |
|---|---|
| SUCCESS | Chuyển Incident sang RESOLVED. |
| EXECUTION_FAILED | Ghi nhận thất bại và đánh giá điều kiện retry. |
| VERIFICATION_FAILED | Không xác nhận phục hồi và không tự động retry. |
| MANAGEMENT_BLOCKED | Không thực thi playbook khi kênh quản trị không khả dụng. |
| APPROVAL_EXPIRED | Không thực thi action và giữ Incident chưa được giải quyết. |
| MANUAL_REQUIRED | Yêu cầu người vận hành tiếp tục xử lý. |

## 6. Quan hệ với các thành phần khác

- Alert cung cấp thông tin phát hiện sự cố.
- Server xác định đối tượng gặp sự cố.
- Automation Job ghi nhận từng lần thực thi remediation.
- Approval Request kiểm soát action MEDIUM và HIGH.
- Incident Event lưu lịch sử xử lý và thay đổi trạng thái.
- Audit Log hỗ trợ truy vết thao tác người dùng và hệ thống.

## 7. Quy tắc nghiệp vụ

- Một Incident có thể liên kết với nhiều Automation Job.
- Chỉ xác nhận phục hồi khi đáp ứng điều kiện verification.
- Không đóng Incident khi chưa chuyển sang RESOLVED.
- Retry không tạo lại hoặc ghi đè lịch sử job cũ.
- Auto-remediation chỉ retry tối đa một lần khi execution failed.
- Manual remediation không tự động retry.
- Sự cố tái diễn tạo Incident mới, không thay đổi Incident đã RESOLVED hoặc CLOSED.
- Các thay đổi trạng thái được ghi nhận trong Incident Timeline.

## 8. Tài liệu liên quan

- [SRS](../SRS.md)
- [SDD](../SDD.md)
- [DG-04 – Database ERD](database-erd.md)
- [DG-05 – Remediation Sequence](remediation-sequence.md)
- [DG-06 – Approval Workflow](approval-workflow.md)

# DG-03 – Use Case Diagram

**Đề tài:** Thiết kế và xây dựng nền tảng giám sát và tự động hóa hạ tầng Cloud phục vụ vận hành hệ thống.

**Phụ trách:** Nguyễn Thế Gia Bảo – Application / Integration

## 1. Mục đích

Mô tả các chức năng của Operations Portal, tác nhân tham gia và phạm vi quyền của từng vai trò trong hệ thống.

## 2. Use Case Diagram

```mermaid
flowchart LR
    V[Viewer]
    O[Operator]
    A[Admin]
    S[SYSTEM]
    ID[Microsoft Entra ID]
    AM[Alertmanager]
    AN[Ansible]
    MAIL[Email Service]

    subgraph Portal["Operations Portal"]
        UC01([UC-01: Đăng nhập])
        UC02([UC-02: Theo dõi Dashboard])
        UC03([UC-03: Quản lý Inventory])
        UC04([UC-04: Theo dõi và xác nhận Alert])
        UC05([UC-05: Manual Remediation])
        UC06([UC-06: Auto-remediation])
        UC07([UC-07: Theo dõi Automation Job])
        UC08([UC-08: Yêu cầu MEDIUM/HIGH])
        UC09([UC-09: Approve / Reject])
        UC10([UC-10: Quản lý Incident])
        UC11([UC-11: Tự động cập nhật Incident])
        UC12([UC-12: Email Notification])
        UC13([UC-13: Audit Log])
        UC14([UC-14: Đăng xuất])
    end

    V --- UC01 & UC02 & UC07 & UC14
    O --- UC01 & UC02 & UC04 & UC05 & UC07 & UC08 & UC10 & UC13 & UC14
    A --- UC01 & UC02 & UC03 & UC04 & UC05 & UC07 & UC08 & UC09 & UC10 & UC13 & UC14

    S --- UC06 & UC11 & UC12

    ID --- UC01
    AM --- UC06
    AN --- UC05 & UC06
    MAIL --- UC12

    UC08 -.->|Yêu cầu phê duyệt| UC09
    UC09 -.->|Approved| UC05
    UC05 -.-> UC11
    UC06 -.-> UC11
    UC11 -.-> UC12
```

## 3. Danh sách Actor

| Actor | Vai trò |
|---|---|
| Admin | Quản trị hệ thống, thực hiện remediation và phê duyệt yêu cầu. |
| Operator | Giám sát, xử lý sự cố và gửi yêu cầu theo quyền. |
| Viewer | Theo dõi thông tin và lịch sử hệ thống. |
| SYSTEM | Thực hiện các tác vụ tự động theo chính sách. |
| Microsoft Entra ID | Xác thực người dùng. |
| Alertmanager | Gửi cảnh báo đến Operations Portal. |
| Ansible | Thực thi các playbook quản trị hạ tầng. |
| Email Service | Gửi thông báo. |

## 4. Đặc tả Use Case

| ID | Use Case | Mô tả |
|---|---|---|
| UC-01 | Đăng nhập | Xác thực và xác định quyền người dùng. |
| UC-02 | Theo dõi Dashboard | Theo dõi metrics và trạng thái hệ thống. |
| UC-03 | Quản lý Inventory | Thêm, cập nhật và quản lý máy chủ. |
| UC-04 | Quản lý Alert | Theo dõi và xác nhận cảnh báo theo quyền. |
| UC-05 | Manual Remediation | Thực thi action thủ công theo quyền và mức rủi ro. |
| UC-06 | Auto-remediation | Tự động xử lý sự cố theo chính sách. |
| UC-07 | Automation Job | Theo dõi lịch sử và kết quả thực thi. |
| UC-08 | Approval Request | Tạo yêu cầu thực hiện action MEDIUM hoặc HIGH. |
| UC-09 | Approval Decision | Phê duyệt hoặc từ chối yêu cầu. |
| UC-10 | Incident Management | Tiếp nhận, theo dõi, xử lý và đóng sự cố. |
| UC-11 | Incident Update | Tự động cập nhật Incident theo kết quả xử lý và verification. |
| UC-12 | Notification | Gửi thông báo qua email. |
| UC-13 | Audit Log | Tra cứu lịch sử thao tác hệ thống. |
| UC-14 | Đăng xuất | Kết thúc phiên đăng nhập. |

## 5. Ma trận phân quyền

| Chức năng | Admin | Operator | Viewer |
|---|---|---|---|
| Dashboard | Có | Có | Có |
| Xem Inventory | Có | Có | Có |
| Quản lý Inventory | Có | Không | Không |
| Xem Alerts | Có | Có | Có |
| Acknowledge Alert | Có | Có | Không |
| Manual LOW | Có | Có | Không |
| Request MEDIUM | Có | Có | Không |
| Request HIGH | Có | Không | Không |
| Approve / Reject | Có | Không | Không |
| Xem Automation Jobs | Có | Có | Có |
| Xem Incident | Có | Có | Có |
| Acknowledge / Close Incident | Có | Có | Không |
| Audit Log | Có | Có | Không |
| Xem danh sách Users | Có | Không | Không |

## 6. Quy tắc nghiệp vụ

- Người dùng chỉ được thực hiện thao tác phù hợp với vai trò.
- Action LOW được thực thi sau khi đáp ứng các điều kiện an toàn.
- Action MEDIUM và HIGH phải được phê duyệt trước khi thực thi.
- Request bị từ chối hoặc hết hạn không được thực thi.
- Operator không được yêu cầu action HIGH hoặc phê duyệt request.
- Không thực thi trùng action đang được xử lý trên cùng target.
- Remediation chỉ được xác nhận thành công khi verification đạt.
- Incident chỉ được đóng sau khi chuyển sang RESOLVED.
- Các thao tác và thay đổi trạng thái được ghi nhận để phục vụ truy vết.

## 7. Tài liệu liên quan

- [SRS](../SRS.md)
- [SDD](../SDD.md)
- [Requirements Traceability Matrix](../requirements-traceability-matrix.md)
- [DG-04 – Database ERD](database-erd.md)
- [DG-05 – Remediation Sequence](remediation-sequence.md)
- [DG-06 – Approval Workflow](approval-workflow.md)
- [DG-07 – Incident State Diagram](incident-state-diagram.md)

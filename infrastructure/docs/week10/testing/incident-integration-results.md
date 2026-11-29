# Week 10 – Incident Integration Test Results

## 1. Objective

Kiểm chứng khả năng tích hợp giữa Infrastructure và Application trong quy trình Incident Management trên môi trường Hybrid Cloud.

- Testing Date: 28/11/2026
- Infrastructure Execution Host: MON01
- Testing Method: End-to-End Integration Testing

## 2. Responsibility

| Infrastructure | Application |
|---|---|
| Tạo sự cố trên target thật | Incident Detection |
| Kiểm tra trạng thái dịch vụ | Incident Lifecycle |
| Cung cấp Ansible Playbook | Remediation Integration |
| Phân tích lỗi thực thi | Risk-based Approval |
| Xác minh phục hồi | RBAC and Audit Trail |
| Khôi phục môi trường | Integration Evidence |

## 3. Test Results

| Test ID | Scenario | Target | Result |
|---|---|---|---|
| TC01 | Incident Creation | WEB01 | PASS |
| TC02 | Automatic Remediation | WEB01, APP01, WIN01, AZURE01 | PASS |
| TC03 | Execution Failed | WEB01 | PASS |
| TC04 | Verification Failed | APP01 | PASS |
| TC05 | Manual Handling and Approval | APP01 | PASS after retest |
| TC06 | Recurring Incident | WEB01 | PASS |
| TC07 | RBAC and Audit Trail | Portal | PASS |
| TC08 | Management Blocked | WEB01 | PASS after retest |

Kết quả tổng hợp dựa trên quá trình kiểm thử phối hợp và xác nhận của hai bên. TC03–TC08 sử dụng các tình huống đại diện, không lặp lại toàn bộ kịch bản của những tuần trước.

## 4. Detailed Integration Results

### 4.1. Incident Creation and Automatic Remediation

Thực hiện dừng Nginx trên WEB01 để kiểm tra khả năng phát hiện và xử lý sự cố tự động.

| Attribute | Result |
|---|---|
| Incident ID | INC-069 |
| Job ID | JOB-093 |
| Target | WEB01 |
| Action | restart_nginx |
| Detected Time | 28/11/2026 14:53 |
| Resolved Time | 28/11/2026 14:54 |
| Job Result | SUCCESS |
| Incident Status | RESOLVED |

Application tạo Incident, thực hiện remediation và cập nhật trạng thái sau khi phục hồi.

### 4.2. Execution and Verification Failure

Sử dụng các failure playbook đã được chuẩn bị và kiểm thử trên MON01.

Kiểm tra khả năng phân biệt Execution Failed và Verification Failed, liên kết Job với Incident và áp dụng Retry Policy hiện có.

Không thay đổi production playbook để tạo lỗi.

Result: PASS theo xác nhận kiểm thử tích hợp.

### 4.3. Manual Handling and Risk-based Approval

Trong lần kiểm thử ban đầu, Docker Service trên APP01 bị dừng nhưng Application vẫn lựa chọn restart_container với LOW Risk.

Các Incident và Job ghi nhận trong quá trình phân tích:

| Incident | Related Jobs | Issue |
|---|---|---|
| INC-077 | JOB-101, JOB-102, JOB-103 | Incorrect action mapping |
| INC-078 | JOB-105, JOB-107 | Incorrect risk classification |
| INC-086 | JOB-108, JOB-109 | Incorrect automatic remediation |

Ansible Error:

```
Cannot connect to the Docker daemon at unix:///var/run/docker.sock.
Is the docker daemon running?
```

Infrastructure kiểm tra:

```
ansible APP01 -m command -a "systemctl is-active docker.service"
```

Actual Result:

```
rc=3
inactive
```

Kết quả xác nhận Docker Service không hoạt động.

Infrastructure khôi phục APP01 bằng restart-docker-service.yml.

```
APP01 : ok=5 changed=1 unreachable=0 failed=0
```

Application được yêu cầu sửa logic lựa chọn Action và Risk trước khi thực hiện remediation.

Sau khi sửa, MEDIUM Risk yêu cầu Approval trước khi thực thi. TC05 được xác nhận PASS.

Không thay đổi Risk Policy hoặc production playbook để xử lý lỗi tích hợp này.

### 4.4. Recurring Incident

Tạo lại sự cố trên WEB01 sau khi dịch vụ đã được phục hồi.

Kiểm tra khả năng tạo Incident mới và bảo toàn lịch sử Incident trước đó.

Result: PASS theo xác nhận kiểm thử.

### 4.5. RBAC and Audit Trail

Kiểm tra quyền thao tác Incident của Admin, Operator và Viewer.

Kiểm tra lịch sử thao tác, Actor, Role và liên kết giữa Incident, Approval và Remediation Job.

Result: PASS theo xác nhận kiểm thử.

### 4.6. Management Blocked

Thực hiện tạo sự cố Nginx và ngắt SSH trên WEB01 có kiểm soát.

Trong lần kiểm thử ban đầu, Application chưa tạo Incident như mong đợi khi management channel không khả dụng.

Application được yêu cầu tách Incident Detection khỏi điều kiện cho phép thực thi remediation.

Retest Result:

| Attribute | Result |
|---|---|
| Incident ID | INC-090 |
| Target | WEB01 |
| Incident Type | nginx_down |
| Risk | LOW |
| Detection Time | 28/11/2026 22:18 |
| Remediation Result | BLOCKED |
| Related Job | None |
| Block Reason | SSH or WinRM was down |

Hệ thống vẫn tạo Incident nhưng không thực thi remediation khi management channel không khả dụng.

Kết quả Blocked được xác nhận trực tiếp trên Portal. Việc khôi phục management channel và dịch vụ được xác nhận trong quá trình kết thúc kiểm thử.

## 5. Incident Lifecycle Validation

| Status | Validation |
|---|---|
| OPEN | Incident được ghi nhận |
| ACKNOWLEDGED | Người vận hành tiếp nhận Incident |
| IN_PROGRESS | Remediation đang thực thi |
| RESOLVED | Dịch vụ đã phục hồi |
| CLOSED | Incident được đóng theo quyền |

Các trạng thái được kiểm thử trong quy trình Automatic và Manual Incident Handling.

Evidence chi tiết cho từng trạng thái, Approval ID, Job ID và Audit Trail do Application phụ trách lưu trữ và đối chiếu.

Infrastructure không tự tạo screenshot hoặc bổ sung ID chưa được xác minh.

## 6. Known Limitations

- HIGH Risk Approval đã được triển khai từ Week 9 nhưng chưa được kiểm thử lại độc lập thông qua Incident Management trong tuần này.
- Azure Reboot Playbook đã được kiểm thử thành công trực tiếp trên MON01.
- Một số kết quả tích hợp được ghi nhận theo xác nhận của thành viên kiểm thử, chưa có đầy đủ ID và screenshot trong thư mục Infrastructure.
- Azure TCP 9100 intermittent timeout được chuyển sang Week 12 để tiếp tục đánh giá.

## 7. Final Result

| Metric | Result |
|---|---|
| Planned Test Cases | 8 |
| Completed Test Cases | 8 |
| Passed after Retest | 8 |
| Infrastructure Blocking Issues | 0 reported |
| Known Infrastructure Issues | 1 |
| Independent HIGH Risk Integration Retest | Not Executed |

**Integration Testing Status: Completed within the agreed representative test scope.**

Week 10 hoàn thành mục tiêu tích hợp Incident Management với Infrastructure và Remediation Workflow hiện có.

Các lỗi thực tế phát sinh trong quá trình kiểm thử được ghi nhận trước khi sửa và retest, không loại bỏ lịch sử thất bại.

Kết quả chi tiết phía Infrastructure được trình bày trong infrastructure-test-results.md.

# Week 10 – Infrastructure Test Results

## 1. Objective

Kiểm chứng khả năng thực thi remediation, xác minh phục hồi dịch vụ và xử lý lỗi trên môi trường Hybrid Cloud trước khi tích hợp Incident Management với Application.

- Testing Date: 26/11/2026
- Execution Host: MON01
- Environment: On-premises and Microsoft Azure

## 2. Infrastructure Baseline

| Component | Result |
|---|---|
| Monitoring Services | 4/4 Active |
| Prometheus Targets | 6/6 UP tại thời điểm kiểm tra |
| Linux Ansible Connectivity | 3/3 PASS |
| Windows Ansible Connectivity | PASS |
| Management Connectivity | 4/4 PASS |
| Automatic Vault Authentication | PASS |

## 3. Production Playbook Testing

| Target | Action | Execution Time | Result |
|---|---|---:|---|
| WEB01 | restart_nginx | 2.508s | PASS |
| APP01 | restart_container | 2.585s | PASS |
| WIN01 | restart_windows_exporter | 4.118s | PASS |
| AZURE01 | restart_nginx | 5.426s | PASS |
| APP01 | restart_docker_service | 5.206s | PASS |
| AZURE01 | reboot_server | 53.020s | PASS |

Tổng cộng: 6/6 production actions được kiểm thử trực tiếp từ MON01.

Đối với Azure Reboot, Boot ID thay đổi sau khi thực thi, đồng thời SSH, Nginx và Node Exporter hoạt động trở lại.

## 4. Controlled Failure Testing

| Target | Failure Type | Execution Time | Exit Code | Result |
|---|---|---:|---:|---|
| WEB01 | Execution Failed | 2.727s | 2 | PASS |
| WEB01 | Verification Failed | 1.759s | 2 | PASS |
| APP01 | Execution Failed | 3.201s | 2 | PASS |
| APP01 | Verification Failed | 1.974s | 2 | PASS |
| WIN01 | Execution Failed | 6.550s | 2 | PASS |
| WIN01 | Verification Failed | 3.756s | 2 | PASS |

Các failure playbook tạo lỗi có kiểm soát tại giai đoạn execution hoặc verification.

PASS trong bảng này nghĩa là playbook tạo ra đúng lỗi mong đợi, không phải remediation thành công.

Verification Failure được mô phỏng bằng controlled failure sau bước kiểm tra dịch vụ thực tế.

Không sử dụng failure playbook trong production remediation.

## 5. Actual Service Recovery Testing

Thực hiện dừng dịch vụ trên target thật, chạy production playbook và xác minh trạng thái sau khi phục hồi.

| Target | Before | After | Execution Time | Result |
|---|---|---|---:|---|
| WEB01 | Nginx inactive, HTTP 000 | Active, HTTP 200 | 2.116s | PASS |
| APP01 | Container stopped, HTTP 000 | Running, HTTP 200 | 2.570s | PASS |
| WIN01 | Exporter stopped, HTTP 000 | Running, HTTP 200 | 3.612s | PASS |
| AZURE01 | Nginx inactive, HTTP 000 | Active, HTTP 200 | 5.247s | PASS |

- Total Test Cases: 4
- Passed: 4
- Failed: 0
- Average Playbook Execution Time: 3.386s

Thời gian trên chỉ phản ánh thời gian thực thi playbook, không đại diện cho MTTR toàn hệ thống.

## 6. Issues and Resolution

### 6.1. Windows Vault Authentication

Ansible không thể giải mã Vault khi thực thi non-interactive do chưa được cung cấp Vault password.

Đã cấu hình Vault Password File trên MON01 và kiểm tra lại Windows connectivity, Windows Exporter remediation.

Result: PASS.

Không lưu Vault password hoặc credential lên GitHub.

### 6.2. WEB01 Failure Simulation

Lần kiểm thử đầu tiên không thể stop Nginx do sudo yêu cầu mật khẩu.

Playbook remediation chạy thành công nhưng chưa chứng minh được khả năng phục hồi từ sự cố thực tế.

Đã thực hiện lại bằng sudo interactive, xác nhận Nginx inactive và HTTP 000 trước khi remediation.

Retest Result: PASS.

### 6.3. Azure Monitoring Connectivity

Phát hiện TCP port 9100 trên AZURE01 đôi lúc bị timeout từ MON01.

Kết quả kiểm tra:

- Node Exporter Service: Active.
- Local Metrics Endpoint: HTTP 200.
- TCP 22: 10/10 Successful.
- TCP 80: 10/10 Successful.
- TCP 9100: 7/10 Successful.

Chưa xác định chính xác nguyên nhân gốc. Vấn đề có thể ảnh hưởng đến tính liên tục của monitoring và khả năng phát hiện sự cố.

Status: Known Issue.

Deferred to Week 12 – Reliability and Resilience.

### 6.4. Application Remediation Mapping

Trong quá trình kiểm thử tích hợp ngày 28/11/2026, Application gọi restart_container khi Docker Service trên APP01 không hoạt động.

Ansible trả về lỗi không thể kết nối Docker daemon.

Infrastructure thực hiện kiểm tra trực tiếp, xác nhận Docker Service inactive và khôi phục bằng restart-docker-service.yml.

Kết quả: 5/5 tasks thành công, không có failed task.

Application sau đó điều chỉnh logic nhận diện sự cố và MEDIUM Risk Approval.

TC05 được xác nhận PASS sau khi retest.

## 7. Evidence

Các minh chứng baseline đã được lưu trong thư mục:

- ../screenshots/infrastructure-baseline/
- ../screenshots/incident-scenario-mapping/
- ../screenshots/service-verification/
- ../screenshots/management-precheck/

Kết quả playbook testing và actual recovery được ghi nhận từ terminal output thực tế.

Screenshot Incident, Job và Approval trong quá trình kiểm thử tích hợp do thành viên phụ trách Application lưu trữ.

Không tạo ảnh thay thế cho những kết quả chưa có screenshot.

## 8. Final Result

| Test Group | Result |
|---|---|
| Production Playbook Testing | 6/6 PASS |
| Controlled Failure Testing | 6/6 PASS |
| Actual Service Recovery | 4/4 PASS |
| Non-interactive Ansible Execution | PASS |
| Azure Monitoring Reliability | Known Issue |

**Infrastructure Status: PASS with Known Issue.**

Infrastructure đã sẵn sàng phục vụ Incident Management Integration.

Các playbook đã được cập nhật và kiểm thử trên MON01. Việc đồng bộ source code lên GitHub được thực hiện riêng, không mặc định đã hoàn tất.

# System Operations Guide

## 1. Mục đích

Hướng dẫn giám sát, vận hành và xử lý sự cố
trên môi trường Hybrid Cloud.

## 2. Giám sát hệ thống

- Theo dõi Dashboard và trạng thái các Target.
- Kiểm tra Prometheus, Grafana và Alertmanager.
- Theo dõi Alert, Incident và Automation Job.
- Kiểm tra kết nối quản trị SSH và WinRM.

## 3. Quy trình xử lý sự cố

1. Tiếp nhận Alert và xác định Target gặp sự cố.
2. Kiểm tra trạng thái dịch vụ và nguyên nhân.
3. Kiểm tra Management Channel.
4. Lựa chọn Remediation Action phù hợp.
5. Thực hiện Approval nếu action yêu cầu.
6. Thực thi Ansible Playbook.
7. Verification trạng thái dịch vụ.
8. Ghi nhận kết quả và cập nhật Incident.

## 4. Remediation Actions

| Target | Action | Risk |
|---|---|---|
| WEB01 | restart_nginx | LOW |
| APP01 | restart_container | LOW |
| WIN01 | restart_windows_exporter | LOW |
| AZURE01 | restart_nginx | LOW |
| APP01 | restart_docker_service | MEDIUM |
| AZURE01 | reboot_server | HIGH |

## 5. Xử lý kết quả vận hành

| Trạng thái | Cách xử lý |
|---|---|
| SUCCESS | Xác nhận dịch vụ đã phục hồi |
| EXECUTION_FAILED | Kiểm tra lỗi thực thi và điều kiện retry |
| VERIFICATION_FAILED | Kiểm tra lại trạng thái dịch vụ |
| MANAGEMENT_BLOCKED | Kiểm tra kết nối SSH hoặc WinRM |
| MANUAL_REQUIRED | Yêu cầu người vận hành can thiệp |
| APPROVAL_EXPIRED | Tạo yêu cầu mới khi cần thiết |

## 6. Bảo mật vận hành

- Phân quyền Admin, Operator và Viewer.
- Sử dụng SSH Key và Ansible Vault.
- Kiểm soát action theo Risk Policy.
- Giới hạn kết nối bằng Azure NSG.
- Không lưu credential trực tiếp trong repository.
- Ghi nhận thao tác thông qua Audit Log.

## 7. Tài liệu tham chiếu

- [Incident Handling Runbook](../../infrastructure/docs/week10/runbooks/incident-handling-runbook.md)
- [Failure Recovery Procedures](../../infrastructure/docs/week10/runbooks/failure-recovery-procedures.md)
- [Action Risk Matrix](../../infrastructure/docs/week09/configs/action-risk-matrix.md)
- [Monitoring Recovery](../../infrastructure/docs/week12/testing/monitoring-recovery.md)
- [Security Baseline](../../infrastructure/docs/week11/audit/security-baseline.md)

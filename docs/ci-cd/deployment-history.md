# Deployment History

## 1. Mục đích

Ghi nhận quá trình triển khai, tích hợp và cập nhật
hệ thống từ môi trường hạ tầng ban đầu đến hệ thống
giám sát và tự động hóa hoàn chỉnh trong Lab.

## 2. Lịch sử triển khai

| Giai đoạn | Nội dung triển khai | Trạng thái |
|---|---|---|
| Tuần 1–2 | Xây dựng hạ tầng máy ảo và cấu hình các server | Completed |
| Tuần 3 | Prometheus, Grafana, Alertmanager, Exporters và Tailscale | Completed |
| Tuần 4 | Ansible Control Node và Recovery Playbooks | Completed |
| Tuần 5 | Management Pre-check và Service Verification | Completed |
| Tuần 6 | Controlled Auto-remediation | Completed |
| Tuần 7 | Azure Hybrid Cloud, SSO và Email Notification | Completed |
| Tuần 8 | Manual Remediation, RBAC và Ansible Vault | Completed |
| Tuần 9 | Risk Classification và Approval Workflow | Completed |
| Tuần 10 | Incident Management và Production Playbooks | Completed |
| Tuần 11 | Infrastructure Hardening và Azure NSG | Completed |
| Tuần 12 | Vault Remediation, Playbook Verification và Integration Stability Testing | Completed |

## 3. Phương thức triển khai

| Thành phần | Phương thức |
|---|---|
| Linux / Windows Servers | Cấu hình trực tiếp trên máy chủ |
| Azure Infrastructure | Microsoft Azure Portal |
| Monitoring Services | Systemd và configuration files |
| Infrastructure Automation | Ansible Playbooks |
| Application | Flask runtime |
| Container Workload | Docker |
| Database | SQLite và Database Migrations |
| Source Management | Git và GitHub |

## 4. Tài liệu triển khai

- [Initial Infrastructure Setup](../../infrastructure/docs/setup)
- [Monitoring Setup](../../infrastructure/docs/week03/setup)
- [Ansible Setup](../../infrastructure/docs/week04/setup)
- [Azure Deployment](../../infrastructure/docs/week07/setup/azure01-hybrid-cloud-setup.md)
- [Production Playbooks](../../infrastructure/docs/week10/playbooks/production)
- [Security Hardening](../../infrastructure/docs/week11/configs)
- [Playbook Verification](../../infrastructure/docs/week12/verification/production-playbook-verification.md)
- [Application Deployment Configuration](../../application)

## 5. Ghi chú

Lịch sử trên phản ánh các lần triển khai và cập nhật
thực tế được ghi nhận trong tài liệu dự án.

Các lần chạy CI Pipeline được quản lý riêng trong
Pipeline Run History.

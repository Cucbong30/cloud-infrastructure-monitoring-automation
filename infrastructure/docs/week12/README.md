# Week 12 – Reliability & Stability Testing

## Mục tiêu

Đánh giá độ ổn định và khả năng phục hồi của hệ thống Hybrid Cloud sau khi hoàn thành Security Hardening ở tuần 11.

Tiếp tục xử lý các vấn đề còn tồn tại theo góp ý của GVHD, đồng thời kiểm tra khả năng duy trì hoạt động của hệ thống Monitoring và Automation.

## Phạm vi thực hiện

- Xác minh trực tiếp Production Playbook trên MON01.
- Khắc phục vấn đề Vault Password ngắn (CS-01).
- Đánh giá độ ổn định kết nối AZURE01.
- Theo dõi khả năng thu thập Metrics trong 24 giờ.
- Kiểm thử khả năng tự phục hồi của các dịch vụ Monitoring.
- Phối hợp với Application kiểm thử khả năng xử lý nhiều sự cố đồng thời.

## Kết quả thực hiện

| Nội dung | Kết quả | Trạng thái |
|---|---|---|
| Production Playbook Verification | SHA-256 khớp 3/3 | Completed |
| Vault Password Remediation | Vault Decryption PASS, WIN01 pong | Completed |
| Azure Connectivity | Đã xác nhận kết nối không ổn định | In Progress |
| Alertmanager Automatic Recovery | Tự khởi động lại, Readiness OK | Completed |
| Prometheus Automatic Recovery | Chưa kiểm thử | Pending |
| Monitoring Reliability 24h | Đang thu thập dữ liệu | In Progress |
| Integration Stability Testing | Chờ kiểm thử chung với Application | Pending |

## Tài liệu kỹ thuật

| Tài liệu | Nội dung |
|---|---|
| [Production Playbook Verification](verification/production-playbook-verification.md) | Xác minh SHA-256 giữa MON01 và GitHub |
| [Vault Password Remediation](security/vault-password-remediation.md) | Khắc phục CS-01 và kiểm tra kết nối Ansible |

## Tiếp thu góp ý của GVHD

| Yêu cầu | Kết quả |
|---|---|
| Đọc trực tiếp Production Playbook trên MON01 và đối chiếu SHA-256 | Hoàn thành, 3/3 MATCH |
| Khắc phục Vault Password ngắn | Hoàn thành, CS-01 CLOSED |
| Xử lý SSH timeout trên AZURE01 | Đang thực hiện |

## Kế hoạch kiểm thử còn lại

Tiếp tục thu thập dữ liệu Monitoring, kiểm tra khả năng phục hồi của Prometheus và phối hợp với Application thực hiện Integration Stability Testing.

Kết quả kiểm thử và tài liệu liên quan sẽ được cập nhật sau khi hoàn thành.

## Kết luận

Các nội dung xác minh Production Playbook, thay đổi Vault Password và kiểm thử Alertmanager Automatic Recovery đã hoàn thành.

Hệ thống tiếp tục được theo dõi và đánh giá độ ổn định trước khi thực hiện kiểm thử tích hợp với Application.

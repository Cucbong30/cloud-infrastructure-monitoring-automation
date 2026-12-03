# Tuần 11 – Infrastructure Security Hardening

## 1. Tổng quan

Tuần 11 tập trung vào đánh giá và tăng cường bảo mật hệ thống hạ tầng Hybrid Cloud. Dựa trên kết quả triển khai Monitoring, Automation và Incident Management của các tuần trước, thực hiện rà soát cấu hình, xác định các điểm yếu bảo mật và áp dụng những biện pháp khắc phục phù hợp.

Quá trình hardening phải đảm bảo không làm gián đoạn hoạt động giám sát, kết nối quản trị, xử lý sự cố tự động và tích hợp với Application.

## 2. Mục tiêu

- Đánh giá hiện trạng bảo mật trên toàn bộ hệ thống hạ tầng.
- Kiểm tra và tăng cường bảo mật SSH, WinRM và Ansible Vault.
- Rà soát thông tin xác thực trong mã nguồn và lịch sử Git.
- Tăng cường kiểm soát truy cập thông qua Firewall và Azure NSG.
- Rà soát bảo mật các dịch vụ Monitoring.
- Kiểm thử quy trình phê duyệt đối với tác vụ High Risk.
- Kiểm thử lại hệ thống sau khi thực hiện hardening.

## 3. Phạm vi triển khai

| Máy chủ | Vai trò |
|---|---|
| MON01 | Monitoring và Automation Controller |
| MGMT01 | Management và Tailscale Subnet Router |
| WEB01 | Linux Web Server |
| APP01 | Docker Application Server |
| WIN01 | Windows Server |
| AZURE01 | Azure Cloud Server |

## 4. Kế hoạch thực hiện

- [x] Đồng bộ Production Playbook giữa MON01 và GitHub.
- [x] Đánh giá hiện trạng bảo mật hạ tầng.
- [x] Kiểm tra bảo mật SSH, WinRM và Ansible Vault.
- [ ] Kiểm tra thông tin xác thực trên GitHub.
- [ ] Thực hiện Security Hardening trên hạ tầng Local.
- [ ] Rà soát và tăng cường bảo mật Azure NSG.
- [ ] Tăng cường bảo mật hệ thống Monitoring.
- [ ] Kiểm thử quy trình High Risk Approval.
- [ ] Thực hiện Security Regression Testing.
- [ ] Hoàn thiện tài liệu và minh chứng triển khai.
- [ ] Hoàn thành báo cáo tiến độ tuần 11.

## 5. Cấu trúc thư mục

| Thư mục | Nội dung |
|---|---|
| `audit/` | Kết quả đánh giá hiện trạng và các vấn đề bảo mật |
| `configs/` | Cấu hình và phương án Security Hardening |
| `testing/` | Kịch bản và kết quả kiểm thử |
| `screenshots/` | Hình ảnh minh chứng triển khai thực tế |

## 6. Kết quả kỳ vọng

- Xác định và xử lý các điểm yếu bảo mật trong phạm vi đề tài.
- Hạn chế các kết nối và quyền truy cập không cần thiết.
- Bảo vệ thông tin xác thực và dữ liệu cấu hình.
- Đảm bảo hệ thống Monitoring, Automation và Incident Management hoạt động ổn định sau khi hardening.
- Đảm bảo các tác vụ có mức rủi ro cao được kiểm soát thông qua cơ chế phê duyệt.
- Có đầy đủ tài liệu, kết quả kiểm thử và minh chứng thực tế.

## 7. Tiến độ hiện tại

Đã đồng bộ Production Playbook và thực hiện các bước đánh giá hiện trạng bảo mật, kiểm tra thông tin xác thực. Output Security Baseline của WIN01 cần được đối chiếu lại với minh chứng.

Đang thực hiện kiểm tra thông tin xác thực trên GitHub. Chưa áp dụng các thay đổi Security Hardening.

**Cập nhật:** 03/12/2026.

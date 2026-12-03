# Local Security Hardening

Hình ảnh minh chứng quá trình cấu hình bảo mật SSH, WinRM, Firewall và kiểm tra kết nối hệ thống sau khi thực hiện hardening.

## Danh sách hình ảnh

| Hình ảnh | Nội dung |
|---|---|
| `11-app01-ssh-hardening.png` | Cấu hình SSH và kiểm tra kết nối APP01 |
| `12-web01-ssh-hardening.png` | Cấu hình SSH và kiểm tra kết nối WEB01 |
| `13-azure01-ssh-hardening.png` | Cấu hình SSH và kiểm tra kết nối AZURE01 |
| `14-mon01-ssh-hardening.png` | Cấu hình SSH trên MON01 |
| `15-mgmt01-ssh-hardening.png` | Cấu hình SSH, trạng thái Tailscale và IP Forwarding |
| `16-win01-winrm-hardening.png` | Cấu hình bảo mật WinRM và kiểm tra kết nối Ansible |
| `17-web01-firewall-hardening.png` | Cấu hình UFW và kiểm tra dịch vụ WEB01 |
| `18-win01-firewall-hardening.png` | Giới hạn nguồn truy cập WinRM và Windows Exporter |
| `19-local-security-verification.png` | Kết quả kiểm tra kết nối và dịch vụ Local Infrastructure |

## Kết quả

- Đã cấu hình SSH Hardening trên 5 máy chủ Linux.
- Đã vô hiệu hóa Basic Authentication và AllowUnencrypted trên WIN01.
- Đã cấu hình Firewall trên WEB01 và WIN01.
- Giữ nguyên Ansible Vault và các thông tin xác thực hiện tại.
- Local Infrastructure Verification: 6/6 PASS.
- Kiểm thử tích hợp với Application sẽ thực hiện bổ sung.

Ngày thực hiện: 03/12/2026.

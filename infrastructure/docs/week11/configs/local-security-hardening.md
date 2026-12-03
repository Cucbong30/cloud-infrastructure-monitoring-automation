# Local Security Hardening – Week 11

## 1. Mục đích

Tăng cường bảo mật hạ tầng dựa trên kết quả Security Baseline Audit và Credential Security Audit.

Các thay đổi tập trung vào cấu hình SSH, WinRM và Firewall, đồng thời duy trì khả năng giám sát, quản trị và thực thi Remediation của hệ thống.

**Ngày thực hiện:** 03/12/2026.

## 2. SSH Hardening

### 2.1. Kiểm tra trước khi thay đổi

Kiểm tra khả năng kết nối bằng SSH Key từ MON01 đến WEB01, APP01 và AZURE01.

Kết quả: 3/3 máy chủ trả về Ansible Ping thành công.

### 2.2. Cấu hình triển khai

Tạo file cấu hình riêng tại:

`/etc/ssh/sshd_config.d/00-hardening.conf`

Không chỉnh sửa trực tiếp file cấu hình SSH gốc hoặc các file do Cloud-init quản lý.

| Cấu hình | Trước | Sau |
|---|---|---|
| PermitRootLogin | without-password | no |
| PubkeyAuthentication | yes | yes |
| MaxAuthTries | 6 | 3 |
| PermitEmptyPasswords | no | no |
| KbdInteractiveAuthentication | no | no |

### 2.3. Password Authentication

| Máy chủ | Trước | Sau |
|---|---|---|
| MON01 | yes | yes |
| MGMT01 | yes | yes |
| WEB01 | yes | no |
| APP01 | yes | no |
| AZURE01 | no | no |

MON01 và MGMT01 vẫn sử dụng Password Authentication để phục vụ quản trị môi trường lab.

WEB01, APP01 và AZURE01 sử dụng SSH Key cho kết nối Ansible.

### 2.4. Kiểm tra cấu hình

Các lệnh kiểm tra:

```bash
sudo sshd -t
sudo systemctl reload ssh
systemctl is-active ssh
```

Sau khi thay đổi, kiểm tra lại kết nối Ansible từ MON01.

| Máy chủ | Kết quả cấu hình | Kiểm tra kết nối |
|---|---|---|
| APP01 | Completed | PASS |
| WEB01 | Completed | PASS |
| AZURE01 | Completed | PASS |
| MON01 | PASS | Kiểm thử tích hợp bổ sung |
| MGMT01 | PASS | Kiểm thử tích hợp bổ sung |

SSH và Tailscale trên MGMT01 vẫn hoạt động. IP Forwarding được giữ nguyên.

## 3. WinRM Hardening

### 3.1. Kiểm tra trước khi thay đổi

Kiểm tra khả năng kết nối WinRM với chế độ bắt buộc mã hóa thông điệp.

```bash
ansible WIN01 -m ansible.windows.win_ping \
-e ansible_winrm_message_encryption=always
```

Kết quả: PASS.

### 3.2. Cấu hình triển khai

Thực hiện trên WIN01 bằng PowerShell Administrator:

```powershell
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $false
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $false
```

### 3.3. Kết quả

| Hạng mục | Trước | Sau |
|---|---|---|
| Basic Authentication | True | False |
| AllowUnencrypted | True | False |
| Negotiate | True | True |
| Kerberos | True | True |
| WinRM Port | 5985 | 5985 |
| WinRM Service | Running | Running |

Kiểm tra lại từ MON01:

```bash
ansible WIN01 -m ansible.windows.win_ping
```

Kết quả: PASS.

Không thay đổi tài khoản Windows, Ansible Vault hoặc phương thức xác thực NTLM.

## 4. Ansible Vault Review

Kiểm tra định dạng mã hóa và khả năng giải mã Ansible Vault.

| Hạng mục | Kết quả |
|---|---|
| Encryption | AES256 |
| Vault File Permission | 600 |
| Vault Password File Permission | 600 |
| Vault Decryption | PASS |
| Password Rotation | Không thực hiện |

Mật khẩu mã hóa Vault hiện tại có khả năng quá ngắn. Tuy nhiên, chưa thực hiện thay đổi để tránh ảnh hưởng đến hệ thống Automation và Application đang sử dụng.

Giữ nguyên Vault Password, Vault Configuration và thông tin xác thực WIN01.

Vấn đề độ mạnh mật khẩu được ghi nhận là hạn chế cần cải thiện.

## 5. Linux Firewall Hardening

### 5.1. WEB01

Trước khi triển khai, UFW chưa được kích hoạt và chưa có rule giới hạn truy cập.

Cấu hình Firewall:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow from 192.168.10.10 to any port 22 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 9100 proto tcp

sudo ufw enable
```

### 5.2. Firewall Rules

| Port | Source | Action | Mục đích |
|---|---|---|---|
| TCP 22 | 192.168.10.10 | Allow | Ansible SSH |
| TCP 80 | 192.168.10.0/24 | Allow | Nginx và Service Verification |
| TCP 9100 | 192.168.10.0/24 | Allow | Node Exporter |

Default Incoming: Deny.

Default Outgoing: Allow.

Firewall được kích hoạt cùng hệ điều hành.

### 5.3. Kết quả kiểm thử WEB01

| Hạng mục | Kết quả |
|---|---|
| UFW Status | Active |
| Ansible SSH | PASS |
| Nginx | HTTP 200 |
| Node Exporter | HTTP 200 |

### 5.4. Các máy chủ còn lại

| Máy chủ | Trạng thái | Lý do |
|---|---|---|
| MON01 | Deferred | Cần xác nhận nguồn truy cập Application và Monitoring API |
| APP01 | Deferred | Cần kiểm tra Docker Port Publishing và Application |
| MGMT01 | Deferred | Cần bảo toàn Tailscale Subnet Routing |
| AZURE01 | Pending | Thực hiện trong bước Azure NSG Hardening |

Chưa kích hoạt UFW trên các máy chủ này do cần kiểm tra thêm các kết nối phụ thuộc.

## 6. Windows Firewall Hardening

### 6.1. Hiện trạng

Windows Firewall đã được bật trên cả ba Profile:

- Domain.
- Private.
- Public.

Các rule WinRM và Windows Exporter vẫn cho phép phạm vi truy cập rộng.

### 6.2. Điều chỉnh Firewall Rules

| Dịch vụ | Port | Source trước | Source sau |
|---|---|---|---|
| WinRM Domain/Private | 5985 | Any | 192.168.10.10 |
| WinRM Public | 5985 | LocalSubnet | 192.168.10.10 |
| Windows Exporter – Rule 1 | 9182 | Any | 192.168.10.0/24 |
| Windows Exporter – Rule 2 | 9182 | Any | 192.168.10.0/24 |

Giới hạn kết nối WinRM từ MON01 và Windows Exporter từ mạng lab.

### 6.3. Kết quả kiểm thử

| Hạng mục | Kết quả |
|---|---|
| Ansible WinRM | PASS |
| Windows Exporter | HTTP 200 |

Kết nối quản trị và thu thập metrics từ MON01 vẫn hoạt động sau khi điều chỉnh Firewall.

## 7. Local Infrastructure Verification

Kiểm tra lại kết nối quản trị và các dịch vụ sau khi thực hiện hardening.

| Test ID | Máy chủ | Nội dung kiểm tra | Kết quả |
|---|---|---|---|
| SH-01 | WEB01 | Ansible SSH Ping | PASS |
| SH-02 | APP01 | Ansible SSH Ping | PASS |
| SH-03 | WIN01 | Ansible WinRM Ping | PASS |
| SH-04 | WEB01 | Nginx HTTP 80 | HTTP 200 |
| SH-05 | APP01 | Docker Application HTTP 8080 | HTTP 200 |
| SH-06 | WIN01 | Windows Exporter HTTP 9182 | HTTP 200 |

Tổng số kiểm thử: 6.

Thành công: 6.

Thất bại: 0.

Tỷ lệ thành công: 100%.

## 8. Nội dung chưa thực hiện

- Tăng cường độ mạnh mật khẩu Ansible Vault.
- Firewall Hardening trên MON01, APP01 và MGMT01.
- Azure NSG Hardening.
- Kiểm thử kết nối tích hợp với Application.
- Kiểm thử lại toàn bộ Production Playbook sau khi hoàn thành Security Hardening.

Các nội dung trên được giữ lại để thực hiện hoặc đánh giá trong những bước tiếp theo.

## 9. Kết luận

Đã thực hiện SSH Hardening trên năm máy chủ Linux, tăng cường bảo mật WinRM trên WIN01 và điều chỉnh Firewall trên WEB01, WIN01.

Kết quả kiểm thử từ MON01 cho thấy các kết nối quản trị và dịch vụ Local Infrastructure vẫn hoạt động bình thường.

Các cấu hình phụ thuộc Application được giữ nguyên để tránh gián đoạn hệ thống. Kết quả kiểm thử tích hợp sẽ được bổ sung sau khi phối hợp với thành viên phụ trách Application.

# Credential Security Audit – Week 11

## 1. Mục đích

Kiểm tra bảo mật thông tin xác thực và các phương thức kết nối quản trị đang sử dụng trong hệ thống Infrastructure Automation.

Phạm vi kiểm tra:

- SSH Key Permissions.
- Ansible Vault Permissions.
- SSH Authentication Configuration.
- WinRM Authentication and Encryption.

**Ngày thực hiện:** 03/12/2026.

## 2. SSH Key và Ansible Vault

### 2.1. Kiểm tra quyền truy cập file

| Hạng mục | Permission | Kết quả |
|---|---|---|
| SSH Directory | 700 | PASS |
| SSH Private Keys | 600 | PASS |
| SSH Public Keys | 644 | PASS |
| Authorized Keys | 600 | PASS |
| Known Hosts | 600 | PASS |
| Ansible Directory | 700 | PASS |
| Vault Password File | 600 | PASS |
| vault.yml | 600 | PASS |

### 2.2. Kiểm tra cấu hình Ansible

| Hạng mục | Cấu hình |
|---|---|
| Configuration File | `/home/bong/.ansible.cfg` |
| Inventory | `/etc/ansible/hosts` |
| Vault Password File | `/home/bong/.ansible/.vault_pass` |
| Windows Vault | `/etc/ansible/group_vars/windows/vault.yml` |

### 2.3. Nhận xét

- SSH Private Keys chỉ cho phép chủ sở hữu đọc và ghi.
- Public Keys được thiết lập quyền truy cập phù hợp.
- Vault Password File và Vault Configuration được giới hạn quyền truy cập.
- Vault Password File có kích thước 4 byte, cho thấy mật khẩu có khả năng quá ngắn và cần được tăng cường.
- Không hiển thị nội dung mật khẩu hoặc Private Key trong quá trình kiểm tra.

**Minh chứng:**

![SSH and Vault Security](../screenshots/03-credential-security/08-ssh-vault-security.png)

## 3. SSH Authentication Audit

### 3.1. Kết quả kiểm tra

| Cấu hình | MON01 | WEB01 | APP01 | AZURE01 |
|---|---|---|---|---|
| PermitRootLogin | without-password | without-password | without-password | without-password |
| PasswordAuthentication | yes | yes | yes | no |
| PubkeyAuthentication | yes | yes | yes | yes |
| MaxAuthTries | 6 | 6 | 6 | 6 |
| PermitEmptyPasswords | no | no | no | no |

### 3.2. Nhận xét

- Các máy chủ được kiểm tra đều hỗ trợ xác thực bằng SSH Key.
- Không cho phép xác thực bằng mật khẩu rỗng.
- AZURE01 đã vô hiệu hóa Password Authentication.
- MON01, WEB01 và APP01 vẫn cho phép Password Authentication.
- Root Login không cho phép xác thực bằng mật khẩu nhưng chưa bị vô hiệu hóa hoàn toàn.
- MaxAuthTries đang sử dụng giá trị 6 và cần được xem xét giảm xuống.
- Cấu hình SSH Authentication của MGMT01 chưa được kiểm tra trong bước này.

### 3.3. Phương án đề xuất

- Vô hiệu hóa Root Login nếu không có yêu cầu sử dụng.
- Ưu tiên xác thực bằng SSH Key.
- Rà soát nhu cầu sử dụng Password Authentication.
- Giới hạn số lần xác thực thất bại.
- Kiểm tra kết nối Ansible trước và sau khi thay đổi.
- Duy trì phương án truy cập dự phòng để tránh mất quyền quản trị máy chủ.

**Minh chứng:**

![SSH Authentication Audit](../screenshots/03-credential-security/09-ssh-security-baseline.png)

## 4. WinRM Security Audit

### 4.1. Kết quả kiểm tra WIN01

| Hạng mục | Giá trị hiện tại |
|---|---|
| AllowUnencrypted | True |
| Basic Authentication | True |
| Kerberos Authentication | True |
| Negotiate Authentication | True |
| Certificate Authentication | False |
| CredSSP | False |
| CbtHardeningLevel | Relaxed |
| AllowRemoteAccess | True |
| Listener Transport | HTTP |
| Listener Port | 5985 |
| Listener Address | All |
| IPv4Filter | All |
| IPv6Filter | All |
| HTTPS Listener | Not configured |

### 4.2. Nhận xét

- WinRM đang hoạt động thông qua HTTP trên port 5985.
- Basic Authentication đang được kích hoạt.
- AllowUnencrypted đang được bật, cho phép các kết nối không mã hóa.
- WinRM Listener chưa được giới hạn theo giao diện mạng.
- Ansible hiện sử dụng NTLM để kết nối quản trị WIN01.
- NTLM hỗ trợ mã hóa thông điệp trên kết nối HTTP. Cần kiểm tra cấu hình thực tế của Ansible trước khi vô hiệu hóa AllowUnencrypted.

### 4.3. Phương án đề xuất

- Vô hiệu hóa Basic Authentication nếu không được sử dụng.
- Vô hiệu hóa AllowUnencrypted sau khi xác nhận kết nối Ansible hỗ trợ mã hóa.
- Giữ phương thức xác thực tương thích với Ansible.
- Giới hạn nguồn truy cập WinRM bằng Windows Defender Firewall.
- Kiểm thử lại kết nối và các tác vụ Remediation trên WIN01.

**Minh chứng:**

![WinRM Security Audit](../screenshots/03-credential-security/10-winrm-security-baseline.png)

## 5. Tổng hợp các vấn đề bảo mật

| ID | Vấn đề phát hiện | Phạm vi | Trạng thái |
|---|---|---|---|
| CS-01 | Vault Password có khả năng quá ngắn | MON01 | Open |
| CS-02 | Password Authentication còn được bật | MON01, WEB01, APP01 | Open |
| CS-03 | Root Login chưa bị vô hiệu hóa hoàn toàn | MON01, WEB01, APP01, AZURE01 | Open |
| CS-04 | MaxAuthTries cần được rà soát | Linux Servers đã kiểm tra | Open |
| CS-05 | WinRM AllowUnencrypted được bật | WIN01 | Open |
| CS-06 | WinRM Basic Authentication được bật | WIN01 | Open |
| CS-07 | WinRM Listener lắng nghe trên nhiều giao diện mạng | WIN01 | Open |
| CS-08 | Chưa kiểm tra SSH Authentication | MGMT01 | Pending Audit |

## 6. Nguyên tắc bảo mật thông tin xác thực

- Không lưu Private Key, Password hoặc API Token trong Git Repository.
- Sử dụng Ansible Vault để bảo vệ thông tin xác thực.
- Giới hạn quyền truy cập các file chứa thông tin xác thực.
- Không đưa thông tin nhạy cảm vào hình ảnh minh chứng.
- Kiểm thử kết nối quản trị sau mỗi thay đổi bảo mật.
- Không thay đổi quyền hoặc phương thức xác thực khi chưa xác định ảnh hưởng đến hệ thống Automation.

## 7. Kết luận

Đã thực hiện kiểm tra quyền truy cập SSH Key, Ansible Vault, cấu hình SSH Authentication trên bốn máy chủ Linux và WinRM trên WIN01.

Quyền truy cập các file chứa thông tin xác thực đã được thiết lập phù hợp. Các vấn đề còn tồn tại chủ yếu liên quan đến độ mạnh của Vault Password, cấu hình SSH Authentication và WinRM.

Các vấn đề trên sẽ được xử lý và kiểm thử trong giai đoạn Security Hardening.

Tại thời điểm kiểm tra, chưa thực hiện thay đổi cấu hình bảo mật trên các máy chủ.

# Vault Password Remediation

## Mục đích

Khắc phục vấn đề CS-01 được phát hiện trong Credential Security Audit tuần 11. Vault Password hiện tại có độ dài thấp, chưa đảm bảo mức độ bảo mật cần thiết.

Thực hiện thay đổi mật khẩu mã hóa Ansible Vault mà không thay đổi thông tin đăng nhập WIN01 hoặc ảnh hưởng đến các Production Playbook.

## Môi trường thực hiện

| Thành phần | Thông tin |
|---|---|
| Management Server | MON01 |
| Target | WIN01 |
| Security Issue | CS-01 |
| Vault Encryption | AES256 |
| Vault File | `/etc/ansible/group_vars/windows/vault.yml` |
| Password File | `/home/bong/.ansible/.vault_pass` |
| Ngày thực hiện | 15/12/2026 |

## Thực hiện

### Backup và tạo Vault Password mới

Sao lưu Vault File và Vault Password hiện tại để phục vụ rollback nếu quá trình thay đổi thất bại.

Tạo mật khẩu mới gồm 32 ký tự ngẫu nhiên bằng OpenSSL:

```bash
openssl rand -hex 16 > ~/.ansible/.vault_pass.new
chmod 600 ~/.ansible/.vault_pass.new
```

### Thay đổi Vault Password

Sử dụng Ansible Vault Rekey để thay đổi mật khẩu mã hóa.

```bash
sudo ansible-vault rekey \
--vault-password-file /home/bong/.ansible/.vault_pass \
--new-vault-password-file /home/bong/.ansible/.vault_pass.new \
/etc/ansible/group_vars/windows/vault.yml
```

Trong lần thực hiện đầu tiên, Ansible Vault báo lỗi do user không có quyền ghi vào thư mục chứa Vault File.

```text
ERROR! Destination '/etc/ansible/group_vars/windows' not writable
```

Khắc phục bằng cách sử dụng sudo để thực hiện Rekey, sau đó khôi phục quyền sở hữu và quyền truy cập của Vault File.

Không thay đổi quyền truy cập của thư mục chứa Vault.

### Cập nhật Vault Password File

```bash
mv ~/.ansible/.vault_pass.new ~/.ansible/.vault_pass
chmod 600 ~/.ansible/.vault_pass
```

Giữ nguyên đường dẫn Vault Password File để không cần thay đổi cấu hình Ansible hiện tại.

## Kiểm thử sau thay đổi

Kiểm tra quyền truy cập và kích thước Password File:

```bash
stat -c '%n | Permission: %a | Size: %s bytes' ~/.ansible/.vault_pass
```

Kiểm tra khả năng giải mã Vault mà không hiển thị thông tin xác thực:

```bash
ansible-vault view /etc/ansible/group_vars/windows/vault.yml >/dev/null \
&& echo "Vault Decryption: PASS"
```

Kiểm tra kết nối quản trị WIN01:

```bash
ansible WIN01 -m ansible.windows.win_ping
```

Kết quả thực tế:

```text
/home/bong/.ansible/.vault_pass | Permission: 600 | Size: 33 bytes
Vault Decryption: PASS

WIN01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## Kết quả trước và sau Remediation

| Hạng mục | Before | After |
|---|---|---|
| Password File Size | 4 bytes | 33 bytes |
| Password Generation | Mật khẩu ngắn | 32 ký tự ngẫu nhiên |
| File Permission | 600 | 600 |
| Vault Encryption | AES256 | AES256 |
| Vault Decryption | PASS | PASS |
| WIN01 Management Connectivity | PASS | PASS |

Kích thước 33 bytes của Password File bao gồm 32 ký tự mật khẩu và một ký tự xuống dòng.

Sau khi xác nhận Vault giải mã thành công và WIN01 vẫn có thể được quản trị bằng Ansible, bản backup tạm thời tạo trong quá trình Rekey được xóa.

## Kết luận

Vấn đề CS-01 đã được khắc phục bằng cách thay đổi Vault Password sang mật khẩu ngẫu nhiên có độ dài 32 ký tự.

Ansible Vault vẫn giải mã thành công và kết nối quản trị WIN01 hoạt động bình thường sau khi thay đổi.

Không thay đổi tài khoản WIN01, Inventory hoặc Production Playbook.

| Security Issue | Remediation | Verification | Status |
|---|---|---|---|
| CS-01 | Vault Password Rotation | Vault Decryption và WIN01 win_ping | CLOSED |

Kết quả: **PASS**.

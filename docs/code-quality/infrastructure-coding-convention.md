# Infrastructure Coding Convention

## 1. Quy tắc chung

- Sử dụng UTF-8 và định dạng xuống dòng LF.
- Đặt tên file rõ ràng, phản ánh chức năng.
- Không lưu thông tin xác thực trực tiếp trong mã nguồn.
- Tách biệt cấu hình, playbook và tài liệu kiểm thử.

## 2. Ansible và YAML

- Sử dụng 2 khoảng trắng khi thụt dòng.
- Không sử dụng Tab.
- Mỗi task có tên mô tả nhiệm vụ.
- Tên biến sử dụng snake_case.
- Tên playbook sử dụng chữ thường và dấu gạch ngang.
- Ưu tiên Ansible Module thay cho Shell Command.
- Kiểm tra điều kiện trước và sau khi thực thi.
- Giới hạn phạm vi target của từng playbook.

## 3. Shell Script

- Khai báo interpreter phù hợp.
- Kiểm tra exit code và xử lý lỗi.
- Sử dụng dấu ngoặc kép khi tham chiếu biến.
- Không ghi mật khẩu, token hoặc private key vào log.
- Giới hạn thời gian chờ đối với kết nối mạng.

## 4. Monitoring Configuration

- Thống nhất tên job, instance và environment.
- Phân biệt cấu hình Monitoring và Alert Rules.
- Kiểm tra cú pháp cấu hình trước khi áp dụng.
- Không thay đổi threshold nếu chưa đánh giá ảnh hưởng.

## 5. Security

- Sử dụng Ansible Vault để bảo vệ credential.
- Giới hạn quyền truy cập SSH Key và Vault Password.
- Không commit file chứa secret lên GitHub.
- Rà soát thay đổi bằng công cụ quét secret.
- Áp dụng nguyên tắc phân quyền tối thiểu.

## 6. Git Convention

| Prefix | Mục đích |
|---|---|
| feat | Bổ sung chức năng |
| fix | Khắc phục lỗi |
| docs | Cập nhật tài liệu |
| test | Bổ sung kiểm thử |
| refactor | Cải thiện cấu trúc mã nguồn |
| chore | Bảo trì và cập nhật cấu hình |

## 7. Quy trình kiểm tra

- Kiểm tra cú pháp và cấu hình.
- Kiểm tra thông tin nhạy cảm.
- Kiểm thử trên môi trường Lab.
- Xác nhận kết quả thực thi và verification.
- Cập nhật tài liệu liên quan.

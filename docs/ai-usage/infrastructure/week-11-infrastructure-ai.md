# Nhật ký AI Infrastructure – Tuần 11

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: Gemini
- Tuần thực hiện: 11

## Mục đích sử dụng

Tham khảo Security Hardening, Credential Security, Azure Network Security Group và xử lý lỗi Verification sau khi reboot AZURE01.

## Nội dung sử dụng AI

| Prompt | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Làm thế nào để tăng cường bảo mật SSH và WinRM mà không ảnh hưởng đến kết nối Ansible? | Hạn chế phương thức xác thực không an toàn và giới hạn nguồn kết nối quản trị. | Rà soát cấu hình SSH, WinRM và lựa chọn thiết lập phù hợp với từng máy chủ. |
| Có nên thay đổi Vault Password và áp dụng Firewall trên toàn bộ máy chủ không? | Tăng độ phức tạp của Vault Password và giới hạn các cổng mạng không cần thiết. | Kiểm tra quyền truy cập credential, ghi nhận mật khẩu Vault ngắn và áp dụng Firewall trên các máy chủ phù hợp. |
| Tại sao Azure Reboot thực thi thành công nhưng Verification lại thất bại? | Kiểm tra trạng thái dịch vụ, thời gian phục hồi và nguồn thực hiện Verification. | Kiểm tra Nginx và Node Exporter từ MON01, cung cấp kết quả cho Application. |
| Làm thế nào để giới hạn SSH trên Azure NSG mà vẫn đảm bảo MON01 và laptop có thể truy cập? | Giới hạn TCP port 22 theo Public IP của thiết bị quản trị. | Xác định Public IP của MON01 và laptop, cập nhật NSG và kiểm tra lại kết nối. |

## Kiểm chứng kết quả

- Thực hiện Security Hardening trên 6 máy chủ.
- Rà soát credential và Ansible Vault AES256.
- Giới hạn SSH trên Azure NSG theo Public IP quản trị.
- Kiểm tra 6/6 Monitoring Target ở trạng thái UP.
- Phối hợp xác minh trạng thái AZURE01 sau reboot.
- Ghi nhận tình trạng SSH timeout và Vault Password ngắn để tiếp tục xử lý ở tuần 12.

## Xác nhận

Sinh viên sử dụng AI để tham khảo phương án bảo mật và phân tích nguyên nhân lỗi. Các quyết định cấu hình, triển khai và kiểm thử được thực hiện trực tiếp trên môi trường lab.

**Người lập:** Đỗ Đặng Thái Bảo

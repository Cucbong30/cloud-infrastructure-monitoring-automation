# Secret Scan Report

## 1. Mục đích

Kiểm tra mã nguồn và lịch sử Git nhằm phát hiện mật khẩu, API Key, Access Token và các thông tin xác thực có nguy cơ bị lộ trong repository.

## 2. Thông tin kiểm tra

| Hạng mục | Thông tin |
|---|---|
| Ngày thực hiện | 20/12/2026 |
| Người thực hiện | Đỗ Đặng Thái Bảo |
| Công cụ | Gitleaks 8.30.1 |
| Môi trường | Windows PowerShell |
| Branch | main |
| HEAD Commit | 4cf2054 |
| Phạm vi | Toàn bộ lịch sử Git trong bản clone |

## 3. Kết quả quét

| Chỉ số | Kết quả |
|---|---:|
| Commits Scanned | 262 |
| Data Scanned | 2.74 MB |
| Scan Duration | 5.49s |
| Total Findings | 4 |
| False Positive | 4 |
| Confirmed Secret | 0 |
| Exit Code | 1 |

![Gitleaks Scan Result](screenshots/gitleaks-scan-result.webp)

## 4. Chi tiết phát hiện

| ID | File | Commit | Kết quả |
|---|---|---|---|
| SEC-01 | application/docs/week04/configs/portal.env.example | 64b6de0 | False Positive |
| SEC-02 | application/docs/week03/configs/portal.env.example | 1917297 | False Positive |
| SEC-03 | application/docs/week03/configs/portal.env.example | 6f6fda8 | False Positive |
| SEC-04 | application/.env.example | 15e7534 | False Positive |

## 5. Xác minh kết quả

Cả bốn cảnh báo thuộc quy tắc generic-api-key, xuất hiện tại dòng 6–7 trong các file cấu hình mẫu.

Kiểm tra nội dung tại từng commit xác nhận biến PROMETHEUS_BEARER_TOKEN có độ dài giá trị bằng 0. Dòng tiếp theo là cấu hình PROMETHEUS_VERIFY_SSL.

Các cảnh báo được phân loại là False Positive sau khi đối chiếu mã nguồn.

![Gitleaks Findings Validation](screenshots/gitleaks-findings-validation.webp)

## 6. Kết luận

Gitleaks đã thực hiện quét 262 commits và ghi nhận 4 cảnh báo.

Sau khi xác minh, không có secret thực tế được xác nhận trong các phát hiện của lần quét.

Không thay đổi mã nguồn hoặc lịch sử Git để loại bỏ cảnh báo.

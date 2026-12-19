# Nhật ký AI Application – Tuần 11

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian: 02/12/2026 – 04/12/2026
- Số prompt trong nhật ký gốc: 7

## Mục đích sử dụng

Khắc phục Regression Test, rà soát Security Hardening và hoàn thiện luồng HIGH Risk Approval trên AZURE01.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Sửa hai test lỗi tại commit 1ee9c98 theo góp ý của GVHD. | Xử lý exception RemediationUnavailable và ghi trạng thái MANAGEMENT_BLOCKED thay vì trả HTTP 500. | Sửa logic dispatch, giữ nguyên điều kiện kiểm thử và chạy lại toàn bộ test suite. |
| Bổ sung luồng HIGH Risk Remediation từ trang Jobs. | Áp dụng lại Approval Policy hiện có, không thực thi trực tiếp khi chưa được phê duyệt. | Kiểm tra luồng Manual Request, Approval và Reboot Server trên AZURE01. |
| Sửa tình trạng tạo Incident trùng lặp. | Không lưu riêng phản hồi AI cho prompt này. | Rà soát cơ chế xử lý Incident trùng trong quá trình kiểm thử. |
| Phân tích lỗi Admin đã Approve nhưng Job không chạy hoặc Reboot thành công nhưng Verification Failed. | Kiểm tra quá trình dispatch và điều kiện xác nhận phục hồi sau reboot. | Phối hợp với Infrastructure đối chiếu SSH, Nginx, Node Exporter và kết quả thực thi. |
| Rà soát Security Hardening, RBAC, Approval và Regression Testing. | Hỗ trợ phân tích các trường hợp vượt quyền, mất kênh quản trị và xử lý lỗi. | Kiểm tra quyền thực thi, luồng approval và chạy lại test tự động. |
| Tổng hợp báo cáo tuần 11 theo góp ý của GVHD. | Hỗ trợ tổ chức nội dung từ kết quả kiểm thử và hình ảnh đã cung cấp. | Đối chiếu database, trạng thái request, job và kết quả verification. |

Các prompt khởi động và dừng Portal được lưu trong nhật ký gốc.

## Kiểm chứng kết quả

- Khắc phục hai Regression Test bị lỗi.
- Chạy lại test suite: 122 passed, 0 failed.
- Kiểm tra HIGH Risk Approval trên AZURE01.
- Ghi nhận Request 13 và 14 không đạt post-check.
- Xác nhận Request 17 và Job 127 thành công.
- Thu thập 15 hình ảnh kiểm thử ngày 04/12.

## Xác nhận

Sinh viên trực tiếp chạy test, kiểm tra database và phối hợp xác minh kết quả trên môi trường lab. Không thay đổi điều kiện kiểm thử để che giấu lỗi và không công nhận các job Verification Failed là SUCCESS.

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

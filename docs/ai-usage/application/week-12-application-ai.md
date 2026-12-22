# Nhật ký AI Application – Tuần 12

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian: 09/12/2026 – 16/12/2026
- Số prompt trong nhật ký gốc: 7

## Mục đích sử dụng

Kiểm tra bảo mật thư viện, đánh giá độ ổn định của Application, xử lý nhiều sự cố và kiểm tra khả năng phục hồi khi thành phần phụ thuộc gặp lỗi.

## Nội dung sử dụng AI

| Prompt (tóm tắt) | AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|---|
| Kiểm tra lỗ hổng bảo mật bằng pip-audit và Bandit. | Nâng cấp pytest lên phiên bản đã khắc phục CVE-2025-71176. | Cập nhật dependency và chạy lại pip-audit. |
| Kiểm tra Application khi nhiều Alert đến cùng lúc hoặc Monitoring Backend không khả dụng. | Kiểm soát trạng thái của các job độc lập và xử lý lỗi thành phần phụ thuộc. | Kiểm thử Reliability trên môi trường lab. |
| Kiểm tra khả năng phục hồi khi Application khởi động lại. | Không ghi SUCCESS cho Ansible Job bị gián đoạn trong quá trình thực thi. | Bổ sung cơ chế nhận diện job bị gián đoạn và kiểm thử trạng thái sau restart. |
| Kiểm tra nguồn WinRM Probe và sự không nhất quán giữa Host Detail với Probe Log. | Không lưu riêng phản hồi AI cho prompt này. | Đối chiếu trạng thái WinRM và nguồn kiểm tra với Infrastructure. |
| Sửa Action Mapping khi Docker Service vẫn active nhưng container đã dừng. | Không lưu riêng phản hồi AI cho prompt này. | Kiểm tra sự khác biệt giữa Container Down và Docker Service Down; ghi nhận Incident 111 còn OPEN. |
| Tổng hợp báo cáo tuần 12 theo góp ý của GVHD. | Hỗ trợ tổng hợp kết quả kiểm thử, Security Audit và Reliability. | Đối chiếu playbook, database, hình ảnh và kết quả kiểm tra thực tế. |

Các prompt khởi động và dừng Portal được lưu trong nhật ký gốc.

## Kiểm chứng kết quả

- Chạy test suite: 142 passed, 0 failed.
- Chạy lại pip-audit ngày 16/12, không phát hiện lỗ hổng đã biết.
- Kiểm tra SHA-256 của playbook trực tiếp trên MON01.
- Kiểm tra độ dài file Vault Password mà không hiển thị mật khẩu.
- Ghi nhận SSH AZURE01 vẫn có thời điểm timeout.
- Kiểm thử nhiều sự cố trên các target khác nhau.
- Thu thập 18 hình ảnh và đối chiếu trạng thái Incident, Job, Approval.

## Xác nhận

Sinh viên trực tiếp thực hiện kiểm thử, đối chiếu cơ sở dữ liệu, kiểm tra kết quả quét bảo mật và chịu trách nhiệm về mã nguồn cũng như nội dung báo cáo. Các vấn đề chưa khắc phục được tiếp tục ghi nhận, không tự chuyển thành PASS.

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

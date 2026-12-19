# Nhật ký AI Infrastructure – Tuần 9

- Sinh viên: Đỗ Đặng Thái Bảo
- Công cụ: Gemini
- Tuần thực hiện: 9

## Mục đích sử dụng

Xây dựng kịch bản kiểm thử Approval Workflow và xác minh cơ chế kiểm soát remediation theo ba mức rủi ro LOW, MEDIUM và HIGH.

## Prompt đã sử dụng

```text
Hãy đề xuất các kịch bản kiểm thử thực tế cho Approval Workflow với ba mức LOW, MEDIUM và HIGH, bao gồm Approved, Rejected, Unauthorized và Timeout. Nêu điều kiện PASS/FAIL và cách kiểm chứng trên Ansible.
```

## Nội dung AI phản hồi và sử dụng

| AI phản hồi / đề xuất | Nội dung sinh viên sử dụng |
|---|---|
| Phân biệt trạng thái Approval, Execution và Verification. | Đối chiếu từng giai đoạn xử lý thay vì chỉ dựa vào trạng thái cuối trên Portal. |
| Với request được duyệt, cần xác nhận dịch vụ thực sự phục hồi. | Kiểm tra kết quả Ansible, trạng thái dịch vụ và HTTP endpoint. |
| Với request bị từ chối hoặc không đủ quyền, phải bảo đảm Ansible không thực thi. | Kiểm tra Execution Log và trạng thái thực tế của target. |
| Đánh giá từng kịch bản theo mức rủi ro tương ứng. | Áp dụng LOW trên WEB01, MEDIUM trên APP01 và HIGH trên AZURE01. |

## Kiểm chứng kết quả

- Phối hợp với Application kiểm thử Approval Workflow.
- Kiểm tra các kịch bản Approved, Rejected, Unauthorized và Timeout.
- Xác minh kết quả bằng Ansible Log, trạng thái dịch vụ, HTTP và Boot ID.
- Đối chiếu Risk Matrix với remediation action trên từng target.

## Xác nhận

AI được sử dụng để tham khảo kịch bản và tiêu chí kiểm thử. Sinh viên trực tiếp tạo tình huống, xác minh trạng thái hạ tầng và đối chiếu kết quả với Application.

**Người lập:** Đỗ Đặng Thái Bảo

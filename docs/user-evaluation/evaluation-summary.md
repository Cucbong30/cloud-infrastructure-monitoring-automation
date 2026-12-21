# Evaluation Summary

Báo cáo ngắn để đưa vào hồ sơ và luận văn. Số liệu lấy từ phiếu U01–U08. Kịch bản tác vụ nằm trong [evaluation-plan.md](evaluation-plan.md).

## Người tham gia

Có 8 người, mã ẩn danh U01–U08. Không ghi tên thật, email hoặc số điện thoại.

| Nhóm | Mã | Vai trò | Ngày |
| --- | --- | --- | --- |
| Viewer | U01, U02 | Viewer | 18/12 |
| Operator | U03, U04, U05 | Operator | 19/12 |
| Admin | U06, U07, U08 | Admin | 20/12 |

Mỗi người chỉ làm các tác vụ đúng vai trò đã ghi. Tác vụ khác ghi `Không giao` và không tính vào chỉ số.

## Dữ liệu thu thập

- Thời gian hoàn thành từng tác vụ đã giao
- Kết quả Success hoặc Failed
- Số lần hỗ trợ
- Điểm khảo sát 1–5 cho giao diện, xác định sự cố, remediation, hiển thị kết quả và mức độ hài lòng chung
- Hai câu mở về khó khăn và đề xuất cải thiện
- Feedback lúc làm tác vụ, nếu người dùng có nhận xét

U07 không trả lời hai câu mở.

## Chỉ số

| Chỉ số | Giá trị |
| --- | --- |
| Số người tham gia | 8 |
| Số tác vụ đã giao | 22 |
| Task Success Rate | 100% (22/22) |
| Average Completion Time | 01:28 |
| Average Assistance | 0.18 (4/22) |
| Average Satisfaction | 4.58 / 5 |

Bốn lần hỗ trợ: U01 UT-02, U02 UT-02, U04 UT-05, U06 UT-07. Không có tác vụ Failed.

Điểm trung bình từng câu khảo sát:

| Câu | Điểm trung bình |
| --- | --- |
| Giao diện dễ hiểu và dễ sử dụng | 4.25 |
| Dễ xác định máy chủ gặp sự cố | 4.63 |
| Dễ thực hiện quy trình remediation | 4.75 |
| Kết quả xử lý được hiển thị rõ ràng | 4.38 |
| Mức độ hài lòng chung | 4.88 |

## Phản hồi lúc làm tác vụ

| Mã | Tác vụ | Feedback |
| --- | --- | --- |
| U01 | UT-02 | Màu giao diện hơi khó nhìn |
| U06 | UT-07 | Các thao tác quay lại chưa trơn tru |

## Phản hồi mở

| Mã | Khó khăn | Đề xuất |
| --- | --- | --- |
| U01 | Quan sát Dashboard | Dễ nhận biết cho người mới lần đầu |
| U02 | Quan sát tổng thể Dashboard | Cần đơn giản dễ hiểu hơn |
| U03 | | Font chữ và màu khá khó nhìn 1 chút |
| U04 | | Giao diện Operator và Admin khác nhau nhiều hơn |
| U05 | | Giao diện nên có nút bật tắt chế độ Auto Remediation |
| U06 | | Các thao tác muốn quay lại chưa được tối ưu |
| U08 | | Hệ thống còn hơi giật lag load chậm 1 chút cảm giác chưa trơn tru |

## Cải tiến

Trang Alerts có công tắc cho admin bật hoặc tắt Auto-remediation. Khi tắt, monitoring và Incident vẫn chạy, action LOW chờ chạy thủ công. Ảnh trước và sau nằm trong [screenshots](screenshots/). Các góp ý khác chưa được sửa.

Chi tiết từng dòng nằm trong [participants.md](participants.md) và [evaluation-results.md](evaluation-results.md).

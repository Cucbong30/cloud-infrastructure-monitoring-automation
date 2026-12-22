# Improvements

Sau thực nghiệm đã thêm công tắc Auto-remediation trên trang Alerts. Các góp ý giao diện khác chưa sửa.

Các góp ý đã ghi nhận:

- U01: Quan sát Dashboard. Dễ nhận biết cho người mới lần đầu. Màu giao diện hơi khó nhìn.
- U02: Quan sát tổng thể Dashboard. Cần đơn giản dễ hiểu hơn.
- U03: Font chữ và màu khá khó nhìn 1 chút.
- U04: Giao diện Operator và Admin khác nhau nhiều hơn.
- U06: Các thao tác muốn quay lại chưa được tối ưu. Các thao tác quay lại chưa trơn tru.
- U05: Giao diện nên có nút bật tắt chế độ Auto Remediation.
- U08: Hệ thống còn hơi giật lag load chậm 1 chút cảm giác chưa trơn tru.

Trang Alerts có công tắc cho admin. Khi tắt, monitoring và Incident vẫn chạy, action LOW chờ chạy thủ công. Các góp ý còn lại chưa được sửa.

Ảnh trước và sau nằm trong [screenshots](screenshots/):

- Trước: [alerts-before-switch.jpg](screenshots/alerts-before-switch.jpg)
- Sau, đang bật: [alerts-after-switch-on.jpg](screenshots/alerts-after-switch-on.jpg)
- Sau, đang tắt: [alerts-after-switch-off.jpg](screenshots/alerts-after-switch-off.jpg)

| ID | Phản hồi người dùng | Vấn đề | Cải tiến thực hiện | Kết quả sau cải tiến | Commit |
| --- | --- | --- | --- | --- | --- |
| IMP-02 | U05: Giao diện nên có nút bật tắt chế độ Auto Remediation. | Muốn chuyển Auto và Manual trên Portal, không sửa code | Công tắc Turn off / Turn on trên trang Alerts, chỉ admin bấm được | Khi tắt, monitoring và Incident vẫn chạy. Khi bật, LOW lại tự chạy | 0e06bba |
| — | U01, U02, U03: Dashboard, font và màu khó nhìn với người mới. U04: giao diện Operator và Admin chưa khác nhau rõ. U06: thao tác quay lại chưa tối ưu. U08: tải trang còn chậm, chưa trơn tru. | Giao diện và thao tác điều hướng | Không thực hiện | Không đổi giao diện | — |

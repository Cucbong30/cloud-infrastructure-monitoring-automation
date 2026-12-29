# User Evaluation Plan

## 1. Mục tiêu

Đánh giá khả năng sử dụng Operations Portal đối với người dùng thực tế, thu thập phản hồi và chỉ cải tiến hệ thống khi đã có phản hồi đó.

Phiên bản dùng cho thực nghiệm là Application hiện tại. Không chạy lại automated test trong hạng mục này. Không đổi cấu hình Infrastructure ngoài sự cố có kiểm soát do Infra tạo.

## 2. Người tham gia

Mời 3–5 người. Ưu tiên người không trực tiếp phát triển đề tài.

Mỗi người được ghi bằng mã `U01`, `U02`, `U03`. Không ghi tên thật, email, số điện thoại hoặc thông tin cá nhân khác vào hồ sơ đưa lên GitHub.

Kinh nghiệm IT ghi ngắn, ví dụ: chưa làm vận hành, đã dùng Linux, đã trực hệ thống. Không ghi nơi làm việc.

## 3. Môi trường

- Operations Portal của phiên bản hiện tại.
- Lab Hybrid Cloud: MON01, WEB01, APP01, WIN01, AZURE01.
- Prometheus, Grafana, Alertmanager và Ansible do Infra giữ.
- Infra tạo sự cố có kiểm soát trước hoặc trong phiên. Application không tự tạo sự cố trên máy chủ.

Tài khoản lab có sẵn ba vai trò: `viewer`, `operator`, `admin`. Mật khẩu được đưa trực tiếp cho người tham gia, không ghi vào file này.

Khi trang đăng nhập hiện nút Microsoft, form tài khoản lab nằm trong mục **Lab account**. Người điều phối chỉ nói điều này nếu người dùng không tìm thấy chỗ đăng nhập, và lần đó được tính là một lần hỗ trợ.

## 4. Cách giao việc

Người điều phối giao mục tiêu. Không hướng dẫn trước từng nút bấm.

Nếu người dùng dừng lại và không tự làm tiếp được, người điều phối hỗ trợ một bước và cộng 1 vào cột Assistance. Không làm hộ cả tác vụ.

Bấm giờ từ lúc giao mục tiêu đến lúc người dùng báo xong hoặc bỏ cuộc. Ghi `mm:ss`.

| Kết quả | Khi nào ghi |
| --- | --- |
| Success | Người dùng tự hoàn thành mục tiêu, kể cả khi đã được hỗ trợ |
| Failed | Hết thời gian quan sát, bỏ cuộc, hoặc kết quả không đúng mục tiêu |

Thời gian tối đa quan sát một tác vụ là 8 phút, trừ UT-04 và UT-07 vì remediation và verification có thể chờ dịch vụ. Hai tác vụ đó tối đa 12 phút.

## 5. Tác vụ

| ID | Vai trò | Mục tiêu giao cho người dùng | Đạt khi |
| --- | --- | --- | --- |
| UT-01 | Viewer | Đăng nhập Operations Portal bằng tài khoản Viewer. | Vào được portal và thấy đúng phiên Viewer. |
| UT-02 | Viewer | Trên Dashboard, chỉ ra máy chủ đang gặp sự cố. | Nêu đúng tên máy chủ đang lỗi theo tình huống Infra đã tạo. |
| UT-03 | Operator | Tìm Incident của sự cố đó và xem Incident Timeline. | Mở đúng incident và đọc được các mốc trên timeline. |
| UT-04 | Operator | Thực hiện Manual Remediation cho action LOW Risk. | Job LOW được tạo và chạy theo quyền Operator. Không dùng action MEDIUM hoặc HIGH cho tác vụ này. |
| UT-05 | Operator | Tạo Approval Request cho action MEDIUM Risk. | Có yêu cầu approval MEDIUM. Job chưa chạy trước khi được duyệt. |
| UT-06 | Admin | Tìm yêu cầu đó và thực hiện Approval. | Admin duyệt được yêu cầu. Operator không tự duyệt thay. |
| UT-07 | Admin hoặc Operator | Kiểm tra Job, Verification và kết quả phục hồi. | Người dùng nói được job đã chạy hay chưa, verification đạt hay không, và dịch vụ đã phục hồi hay chưa. |

Một người có thể lần lượt dùng nhiều vai trò nếu buổi thực nghiệm đổi tài khoản. Mỗi dòng kết quả ghi đúng vai trò của tác vụ đó.

Sự cố gợi ý để Infra chuẩn bị, không bắt buộc đủ cả ba nếu lab chỉ tạo được một tình huống:

- LOW: WEB01 Nginx down, hoặc APP01 container down khi Docker vẫn active, hoặc WIN01 exporter down.
- MEDIUM: APP01 Docker service down.
- Không dùng reboot HIGH cho UT-04 hoặc UT-05.

## 6. Thông tin cần thu

Sau mỗi tác vụ ghi vào [evaluation-results.md](evaluation-results.md):

- Completion Time
- Result: Success hoặc Failed
- Assistance: số lần hỗ trợ
- Feedback: khó khăn hoặc nhận xét ngay lúc thao tác

Sau phiên, người dùng chấm 1–5 cho năm câu và trả lời hai câu mở. Mẫu nằm cuối file kết quả.

## 7. Chỉ số

Chỉ tính khi đã có phiên thật. Ô trống không được thay bằng số giả.

| Chỉ số | Cách tính |
| --- | --- |
| Task Success Rate | Số tác vụ Success / Tổng tác vụ đã giao × 100% |
| Average Completion Time | Tổng thời gian các tác vụ Success / Số tác vụ Success |
| Average Assistance | Tổng số lần hỗ trợ / Tổng tác vụ đã giao |
| Average Satisfaction | Tổng điểm các câu 1–5 / Số lượt chấm |

Tác vụ Failed vẫn nằm ở mẫu số của Task Success Rate và Average Assistance. Tác vụ Failed không đưa vào Average Completion Time.

## 8. Cải tiến

Chỉ sửa Application sau khi có phản hồi thật. Mỗi cải tiến ghi vào [improvements.md](improvements.md), kèm ảnh trước và sau trong [screenshots](screenshots/). Nếu được, cho người dùng làm lại tác vụ liên quan.

Không sửa playbook, inventory hay cấu hình máy chủ vì phản hồi giao diện.

## 9. Phân công

| Thành viên | Việc |
| --- | --- |
| Đỗ Đặng Thái Bảo | Lab, sự cố có kiểm soát, kiểm tra phục hồi |
| Nguyễn Thế Gia Bảo | Portal, tài khoản, thu thập phiếu, tổng hợp và cải tiến Application |

## 10. Trạng thái

U01–U08 đã có phiếu tác vụ và khảo sát. Chỉ số tổng hợp đã tính trong evaluation-results.md. Không thực hiện cải tiến giao diện trong đợt này.

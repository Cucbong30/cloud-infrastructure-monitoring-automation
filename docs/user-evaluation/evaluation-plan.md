# User Evaluation Plan

## Mục tiêu

Đánh giá khả năng sử dụng Operations Portal,
mức độ dễ thực hiện các tác vụ vận hành và
khả năng hỗ trợ người dùng xử lý sự cố.

## Người tham gia

Dự kiến 3–5 người tham gia thực nghiệm.

Thông tin người tham gia được ẩn danh
bằng các mã U01, U02, U03...

## Môi trường thực nghiệm

- Operations Portal.
- Monitoring Server MON01.
- WEB01 và APP01.
- Prometheus, Grafana, Alertmanager và Ansible.
- Tài khoản Viewer, Operator và Admin.

## Kịch bản tác vụ

| ID | Tác vụ | Kết quả mong đợi |
|---|---|---|
| UT-01 | Đăng nhập | Truy cập đúng vai trò |
| UT-02 | Theo dõi Dashboard | Xác định máy chủ gặp sự cố |
| UT-03 | Xem Incident | Tìm được thông tin và lịch sử xử lý |
| UT-04 | Manual Remediation | Thực hiện action LOW thành công |
| UT-05 | Request MEDIUM | Tạo yêu cầu đúng quy trình |
| UT-06 | Approval | Phê duyệt yêu cầu theo quyền |
| UT-07 | Kiểm tra kết quả | Xác định trạng thái job và dịch vụ |

## Phương pháp thu thập

- Quan sát trực tiếp thao tác của người dùng.
- Ghi nhận thời gian hoàn thành tác vụ.
- Ghi nhận tác vụ thành công hoặc thất bại.
- Ghi nhận số lần cần hỗ trợ.
- Thu thập nhận xét và đề xuất cải tiến.

## Chỉ số đánh giá

| Chỉ số | Phương pháp đo |
|---|---|
| Task Success Rate | Tác vụ thành công / Tổng tác vụ x 100% |
| Completion Time | Thời gian hoàn thành từng tác vụ |
| User Assistance | Số lần cần người hướng dẫn hỗ trợ |
| Satisfaction | Đánh giá theo thang điểm 1–5 |

## Phân công

| Thành viên | Trách nhiệm |
|---|---|
| Đỗ Đặng Thái Bảo | Chuẩn bị Lab, tình huống sự cố và kiểm chứng phục hồi |
| Nguyễn Thế Gia Bảo | Chuẩn bị Application, thu thập dữ liệu, đánh giá và cải tiến |

## Kết quả mong đợi

Xác định những điểm thuận tiện và hạn chế
trong quá trình sử dụng hệ thống, từ đó
thực hiện cải tiến dựa trên phản hồi thực tế.

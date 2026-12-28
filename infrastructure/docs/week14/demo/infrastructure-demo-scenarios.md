# Infrastructure Demo Scenarios

## Mục tiêu

Chuẩn bị các kịch bản trình diễn khả năng giám sát, phát hiện sự cố và tự động hóa phục hồi dịch vụ trên môi trường Hybrid Cloud.

## Môi trường trình diễn

| Server | Vai trò |
|---|---|
| MON01 | Prometheus, Grafana, Alertmanager, Ansible |
| WEB01 | Nginx Web Server |
| APP01 | Docker và Web Container |
| WIN01 | Windows Server, Windows Exporter |
| AZURE01 | Microsoft Azure Virtual Machine |

## Phân công

| Thành viên | Nhiệm vụ |
|---|---|
| Đỗ Đặng Thái Bảo | Chuẩn bị hạ tầng, tạo sự cố và xác minh dịch vụ |
| Nguyễn Thế Gia Bảo | Thao tác Portal, theo dõi Incident, Approval và Job |

## Kịch bản 1 – Monitoring Overview

- Kiểm tra trạng thái các target trên Prometheus.
- Trình diễn Dashboard Grafana.
- Theo dõi CPU, RAM, Disk và trạng thái dịch vụ.
- Đối chiếu thông tin với Operations Portal.

Kết quả mong đợi: Hệ thống hiển thị trạng thái các máy chủ và Metrics tương ứng.

## Kịch bản 2 – Auto-remediation

Target: WEB01 – Nginx.

Risk Level: LOW.

- Kiểm tra Nginx đang phản hồi HTTP 200.
- Chủ động dừng dịch vụ Nginx.
- Theo dõi Alert và Incident trên Portal.
- Hệ thống tự động thực thi Ansible Playbook.
- Xác minh dịch vụ phục hồi.

Kết quả mong đợi: Job SUCCESS, Incident RESOLVED và Nginx phản hồi HTTP 200.

## Kịch bản 3 – Approval Workflow

Target: APP01 – Docker Service.

Risk Level: MEDIUM.

- Kiểm tra trạng thái Docker và container.
- Mô phỏng sự cố Docker Service.
- Theo dõi Incident và yêu cầu phê duyệt.
- Admin thực hiện phê duyệt trên Portal.
- Theo dõi quá trình thực thi Playbook.
- Xác minh Docker Service và trạng thái ứng dụng.

Kết quả mong đợi: Tác vụ phục hồi chỉ được thực thi sau khi có phê duyệt hợp lệ.

## Kịch bản 4 – Hybrid Cloud Monitoring

Target: AZURE01.

- Trình diễn máy ảo trên Azure Portal.
- Kiểm tra Network Interface, Public IP và NSG.
- Theo dõi Metrics thông qua Prometheus và Grafana.
- Đối chiếu trạng thái máy chủ trên Operations Portal.

Kết quả mong đợi: Trình diễn khả năng giám sát tập trung giữa hạ tầng tại chỗ và Microsoft Azure.

## Phương án dự phòng

- Chuẩn bị hình ảnh và kết quả kiểm thử đã thực hiện.
- Ưu tiên trình diễn các dịch vụ Local nếu kết nối Azure không ổn định.
- Kiểm tra trạng thái dịch vụ, kết nối quản trị và cooldown trước khi demo.
- Khôi phục dịch vụ thủ công nếu quá trình tự động hóa thất bại.

## Trạng thái

Các kịch bản được chuẩn bị trong tuần 14 và dự kiến diễn tập cùng Application trong tuần 15.

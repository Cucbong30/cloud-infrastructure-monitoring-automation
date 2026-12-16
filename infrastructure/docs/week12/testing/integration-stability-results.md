# Integration Stability Testing

## Mục tiêu

Đánh giá khả năng xử lý nhiều sự cố và khả năng duy trì hoạt động của Application khi thành phần Monitoring bị gián đoạn.

Kiểm thử được thực hiện trên môi trường Hybrid Cloud thực tế, tập trung vào độ tin cậy của hệ thống thay vì kiểm thử lại các chức năng riêng lẻ đã hoàn thành trong những tuần trước.

## Môi trường kiểm thử

- Ngày thực hiện: 16/12/2026
- Monitoring Server: MON01
- Targets: WEB01, APP01
- Monitoring Backend: Prometheus
- Automation Engine: Ansible
- Application: Operations Portal

## Concurrent Incident and Remediation

### Kịch bản

Tạo sự cố trên hai máy chủ trong cùng khoảng thời gian kiểm thử:

- WEB01: Dừng dịch vụ Nginx.
- APP01: Dừng container app01-web.

Application chịu trách nhiệm phát hiện sự cố, xác định nguyên nhân, lựa chọn Remediation Action và xử lý theo Risk Policy hiện tại.

### Vấn đề phát hiện

Trong quá trình kiểm thử ban đầu, Application phân loại sự cố container trên APP01 thành Docker Service Down.

| Hạng mục | Kết quả |
|---|---|
| Incident | INC-111 |
| Approval Request | 18 |
| Job | JOB-136 |
| Action | restart_docker_service |
| Risk | MEDIUM |
| Execution | SUCCESS |
| Verification | FAILED |
| Final Status | VERIFICATION_FAILED |

Kiểm tra trực tiếp trên APP01 xác nhận Docker Service vẫn active nhưng container app01-web ở trạng thái Exited.

Kết quả được chuyển cho thành viên Application để điều chỉnh logic xác định nguyên nhân và lựa chọn Remediation Action theo trạng thái thực tế của dịch vụ.

Không thay đổi Production Playbook, Risk Matrix hoặc bỏ qua điều kiện Verification.

### Kết quả kiểm thử lại

Sau khi phối hợp xử lý, hệ thống có thể tiếp nhận và xử lý nhiều sự cố trên các Target khác nhau.

Hai sự cố được tạo trước sau trong cùng đợt kiểm thử, không yêu cầu thực hiện chính xác tại cùng một thời điểm.

Kết quả chi tiết về Job, Incident và thời gian xử lý được lưu phía Application.

## Monitoring Dependency Recovery

### Kịch bản

Tạm thời dừng Prometheus trên MON01 để đánh giá khả năng hoạt động của Operations Portal khi nguồn dữ liệu Monitoring không khả dụng.

```bash
sudo systemctl stop prometheus
```

### Kết quả khi Monitoring bị gián đoạn

| Hạng mục | Kết quả |
|---|---|
| Operations Portal | Vẫn truy cập được |
| Monitoring Backend | DOWN |
| Monitoring Metrics | N/A |
| SSH Management | Vẫn hoạt động |
| WinRM Management | Vẫn hoạt động |
| Dữ liệu đã lưu | Không bị mất |
| Nginx và Application Service | Vẫn hoạt động |

Trong thời gian Prometheus không khả dụng, một số Exporter được hiển thị DOWN và MON01 được hiển thị Unreachable.

Đây là điểm cần lưu ý trong cơ chế hiển thị trạng thái, nhằm phân biệt giữa mất dữ liệu Monitoring và sự cố thực tế trên máy chủ.

### Khôi phục Monitoring

```bash
sudo systemctl start prometheus
curl -s http://localhost:9090/-/ready
```

Sau khi Prometheus được khôi phục, Application tiếp tục nhận dữ liệu Monitoring và cập nhật trạng thái hệ thống.

Không cần khởi động lại Application.

Kết quả kiểm thử phục hồi: PASS.

## Tổng hợp kết quả

| Nội dung | Kết quả |
|---|---|
| Xử lý nhiều sự cố | Đã kiểm thử |
| Phát hiện Action Mapping chưa phù hợp | Đã ghi nhận |
| Application khi Monitoring mất kết nối | PASS |
| Duy trì dữ liệu đã lưu | PASS |
| Monitoring Reconnection | PASS |

## Minh chứng

Các hình ảnh Incident, Remediation Job và Dashboard trước và sau khi Prometheus bị gián đoạn được lưu phía Application.

Infrastructure không lưu trùng lặp các hình ảnh kiểm thử chung.

## Kết luận

Kết quả kiểm thử cho thấy Application có thể duy trì hoạt động khi Prometheus bị gián đoạn và tiếp tục nhận dữ liệu sau khi Monitoring được khôi phục.

Quá trình kiểm thử đồng thời cũng giúp phát hiện vấn đề trong việc phân loại sự cố và lựa chọn Remediation Action trên APP01.

Các kết quả được ghi nhận dựa trên quá trình kiểm thử thực tế giữa Infrastructure và Application.

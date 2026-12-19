# Nhật ký AI Application – Tuần 4

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian sử dụng: 23/10/2026 – 27/10/2026
- Số prompt: 18

## Phạm vi sử dụng

Tích hợp Operations Portal với Ansible Controller trên MON01, chuyển từ Mock Executor sang thực thi playbook thật, xây dựng Automation Jobs, Action Allow-list, Job History, Audit Log và hỗ trợ chỉnh sửa báo cáo tuần 4.

## Prompt đã sử dụng

### Prompt 01 — 23/10/2026 19:22

```text
Ròi bây giờ Hoàn thiện module Automation / Jobs trên Portal.
- Kết nối Portal với Ansible execution layer.
- Chuyển từ mock executor sang chạy playbook thật trong phạm vi allow-list.
- Tạo luồng chọn:
  - Server
  - Automation action
  - Execute
- Hiển thị trạng thái job:
  - Pending
  - Running
  - Success
  - Failed
- Lưu:
  - thời gian chạy,
  - server,
  - action,
  - result,
  - output/error.
- Hiển thị Job History trên Portal.
- Ghi Audit Log cho các thao tác automation.
- Từ Alert hoặc Server Detail có thể trigger remediation phù hợp.
- Xử lý trường hợp Ansible hoặc target server lỗi mà Portal vẫn không crash.
Mục tiêu chung Week 4 nên là chạy được ít nhất 3 flow thật:

Nginx Down → Alert/Portal → Restart Nginx → Healthy

APP01 Container Down → Portal → Restart Container → Healthy

Windows Service Down → Portal → Restart Service → Healthy

Build cho tôi đi
```

### Prompt 02 — 23/10/2026 19:57

```text
Tắt đi
```

### Prompt 03 — 23/10/2026 20:26

```text
Ansible Controller
- Host: MON01
- IP: 192.168.10.10

Available actions

1. WEB01
- Server IP: 192.168.10.11
- Action key: restart_nginx
- Playbook: ~/ansible/playbooks/restart-nginx.yml
- Expected recovery: Nginx :80 UP

2. APP01
- Server IP: 192.168.10.12
- Action key: restart_container
- Container: app01-web
- Playbook: ~/ansible/playbooks/restart-app-container.yml
- Expected recovery: App :8080 UP

3. WIN01
- Server IP: 192.168.10.13
- Action key: restart_windows_exporter
- Service: windows_exporter
- Playbook: ~/ansible/playbooks/restart-windows-exporter.yml
- Expected recovery: Windows Exporter :9182 UP
map action theo allow-list:
restart_nginx
restart_container
restart_windows_exporter

Toi bật tailscale ròi, làm cho tôi đi
Build
```

### Prompt 04 — 23/10/2026 20:34

```text
mở lên cho tôi đi
```

### Prompt 05 — 23/10/2026 20:43

```text
Tại sao restart mà bị failed cái web01
```

### Prompt 06 — 23/10/2026 20:49

```text
Thêm cho tôi đi
```

### Prompt 07 — 23/10/2026 20:58

```text
Toi nhập ròi giờ sao nữa
```

### Prompt 08 — 23/10/2026 20:59

```text
Khởi động lại cho tôi đi
```

### Prompt 09 — 23/10/2026 21:02

```text
Chạy lại portal đi và cho tôi link mở
```

### Prompt 10 — 23/10/2026 21:22

```text
Đổi thời gian về UTC + 7 cho tôi đi
```

### Prompt 11 — 23/10/2026 21:32

```text
tắt đi
```

### Prompt 12 — 27/10/2026 21:55

```text
Sửa cho toi ngoài mấy này map action theo allow-list:
restart_nginx
restart_container
restart_windows_exporter
thì khi máy chết lun cả 2 cái bị tắt unreachable mà khong restart được thì hiện là 1 nội dung khác cho tôi
```

### Prompt 13 — 27/10/2026 22:11

```text
c:\Users\Gia Bao\Downloads\week-03-application.docx Đọc và làm theo form chi tiết như này đầy đủ các link git commit các kiểu đủ loại các ảnh test case cho tuần 4 cho tôi với các nội dung và điều cần lưu ý sau đây:
Kế hoạch cho tuần 4:
Kết nối Portal với Ansible execution.
Hoàn thiện Jobs module.
Lưu execution history.
Hiển thị automation result.
Kết nối alert với remediation action.
Hoàn thiện Audit Log cho automation.

Hoàn thiện module Automation / Jobs trên Portal.
- Kết nối Portal với Ansible execution layer.
- Chuyển từ mock executor sang chạy playbook thật trong phạm vi allow-list.
- Tạo luồng chọn:
  - Server
  - Automation action
  - Execute
- Hiển thị trạng thái job:
  - Pending
  - Running
  - Success
  - Failed
- Lưu:
  - thời gian chạy,
  - server,
  - action,
  - result,
  - output/error.
- Hiển thị Job History trên Portal.
- Ghi Audit Log cho các thao tác automation.
- Từ Alert hoặc Server Detail có thể trigger remediation phù hợp.
- Xử lý trường hợp Ansible hoặc target server lỗi mà Portal vẫn không crash.
Mục tiêu chung Week 4 nên là chạy được ít nhất 3 flow thật:

Nginx Down → Alert/Portal → Restart Nginx → Healthy

APP01 Container Down → Portal → Restart Container → Healthy

Windows Service Down → Portal → Restart Service → Healthy

Ansible Controller
- Host: MON01
- IP: 192.168.10.10

Available actions

1. WEB01
- Server IP: 192.168.10.11
- Action key: restart_nginx
- Playbook: ~/ansible/playbooks/restart-nginx.yml
- Expected recovery: Nginx :80 UP

2. APP01
- Server IP: 192.168.10.12
- Action key: restart_container
- Container: app01-web
- Playbook: ~/ansible/playbooks/restart-app-container.yml
- Expected recovery: App :8080 UP

3. WIN01
- Server IP: 192.168.10.13
- Action key: restart_windows_exporter
- Service: windows_exporter
- Playbook: ~/ansible/playbooks/restart-windows-exporter.yml
- Expected recovery: Windows Exporter :9182 UP
map action theo allow-list:
restart_nginx
restart_container
restart_windows_exporter
Tắt Nginx trên WEB01
→ Portal thấy DEGRADED
→ bấm Restart Nginx
→ Portal gọi automation
→ MON01 chạy restart-nginx.yml
→ Nginx :80 lên lại
→ Portal quay HEALTHY
→ Job History = SUCCESS

1 số yêu cầu cần lưu ý từ giáo viên của báo cáo tuần cho tuần 4:
-3 commit của Gia Bảo có trailer "Co-Authored-By: cursoragent" — thầy ghi nhận sự minh bạch, tuần sau giữ thói quen này.
- Section Gia Bảo có 2 blob link trỏ cùng 1 file (webhooks.py và alert_webhook.py) ở 2 chỗ khác nhau — không sao, nhưng tuần sau nếu nhắc lại cùng file thì dùng 1 link duy nhất.

Thực hiện cho tôi sau đó cũng push lên git cho mục doc với nội dung là week04 và file AI usage qua chỗ bên kia cho tôi nhé
```

### Prompt 14 — 27/10/2026 22:30

```text
Viết lại bỏ khi dựng báo cáo tuần này theo mẫu tuần 3.
bỏ Nhờ sắp báo cáo tuần 4 từ nhật ký job trên lab và form tuần 3.
```

### Prompt 15 — 27/10/2026 22:31

```text
Ròi file báo cáo word của toi sai khi viết xong sao khong thấy trong thư mục download của máy
```

### Prompt 16 — 27/10/2026 22:34

```text
Bỏ cho toi và sửa lại đi . Không đẩy phần này lên nhánh infra
```

### Prompt 17 — 27/10/2026 22:42

```text
Tắt hết cho tôi đi
```

### Prompt 18 — 27/10/2026 23:50

```text
@c:\Users\Gia Bao\Downloads\week-04-application.docx Sửa lại cho tôi link hẳn  hoi ra full link
```

## Nội dung AI hỗ trợ

- Hỗ trợ tích hợp Portal với Ansible Controller trên MON01.
- Đề xuất cơ chế thực thi playbook trong phạm vi Action Allow-list.
- Hỗ trợ xây dựng Automation Jobs và Execution History.
- Hỗ trợ liên kết Alert với Remediation Action.
- Tham khảo hướng xử lý lỗi khi remediation trên WEB01 thất bại.
- Hỗ trợ phân biệt Service Down và Server Unreachable.
- Hỗ trợ điều chỉnh thời gian hiển thị về UTC+7.
- Hỗ trợ chỉnh sửa tài liệu và liên kết GitHub.

## Phần sinh viên tự thực hiện

- Xác định thông tin và đường dẫn kết nối Ansible Controller trên MON01.
- Đối chiếu các action được phép trong Allow-list.
- Phối hợp với Infrastructure để kiểm thử remediation trên WEB01, APP01 và WIN01.
- Kiểm tra trạng thái Automation Jobs và kết quả thực thi thực tế.
- Rà soát tài liệu và đưa báo cáo tuần 4 lên GitHub.

## Xác nhận sử dụng AI

Sinh viên xác nhận các prompt trên là những yêu cầu đã gửi cho Cursor trong tuần 4. Các kết quả AI được đọc, kiểm tra và điều chỉnh khi cần thiết.

Sinh viên chịu trách nhiệm về mã nguồn, kết quả kiểm thử và nội dung báo cáo. AI không thay thế quá trình kiểm thử và nghiệm thu sản phẩm.

Nhật ký được tổng hợp từ tài liệu gốc, không bao gồm toàn bộ phản hồi của AI.

## Tài liệu liên quan

https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/main/application/docs/week04

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

# Nhật ký AI Application – Tuần 3

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian sử dụng: 21/10/2026 – 23/10/2026
- Số prompt: 32

## Phạm vi sử dụng

Tích hợp Prometheus API, xây dựng service layer, PromQL, Alertmanager Webhook, Live Dashboard, xử lý lỗi Monitoring Backend, chuẩn bị Ansible Executor và hỗ trợ chỉnh sửa tài liệu tuần 3.

## Prompt đã sử dụng

### Prompt 01 — 21/10/2026 20:55

```text
application/docs/week03/
├── README.md
├── setup/
├── configs/
├── scripts/
├── tests/
└── screenshots/

Bên Application thì ý nghĩa nên là:
- setup/: cách chạy Flask app, database, dependency, môi trường local
- configs/: config app, .env.example, logging config, integration config
- scripts/: seed data, migration helper, test script, utility script
- tests/: RBAC test, API test, webhook test, Prometheus integration test, failure handling test
- screenshots/: giao diện và evidence
- README.md: tổng hợp công việc Application của tuần

Từ tuần 3 trở đi tôi cần làm theo cấu trúc này trên github, nhớ nhé
```

### Prompt 02 — 22/10/2026 17:29

```text
1. Chuẩn hóa docs
    * application/docs/week03/README.md
    * setup/
    * configs/
    * scripts/
    * tests/
    * screenshots/
2. Portal chạy độc lập
    * Flask chạy local
    * SQLite giữ nguyên
    * Tailscale client trên laptop
3. Prometheus integration
    Portal gọi:
    http://192.168.10.10:9090
    Qua:
    Laptop → Tailscale → MGMT01 → MON01
4. Live metrics
    Dashboard lấy dữ liệu thật thay cho mock:
    * CPU
    * Memory
    * Disk
    * Up/Down
5. Xử lý Prometheus unavailable
    Đây là bắt buộc.
    Khi MON01 down:
    * Portal vẫn chạy
    * Dashboard không crash
    * Metrics hiện N/A
    * hiện Monitoring Backend: Unavailable
    * Inventory/Audit/History vẫn dùng được
6. Alertmanager webhook
    Tạo endpoint kiểu:
    POST /api/alerts/webhook
    xử lý:
    * firing
    * resolved
    * labels
    * instance
    * alertname
    * startsAt/endsAt
7. Alert mapping
    Ví dụ:
7. 168.10.11:9100
    → map vào WEB01
8. Alert persistence
    * lưu SQLite
    * chống duplicate
    * update alert từ firing → resolved
9. Alerts UI
    Hiện:
    * Server
    * Alert name
    * Severity
    * Status
    * Started at
    * Resolved at
10. Audit
    Log:

* alert received
* alert resolved
* Prometheus unavailable
* automation trigger nếu có

- MGMT01 → 192.168.10.5
- MON01 → 192.168.10.10
- WEB01 → 192.168.10.11
- APP01 → 192.168.10.12
- WIN01 → 192.168.10.13
Các service chính:
- Prometheus: http://192.168.10.10:9090
- Prometheus API: http://192.168.10.10:9090/api/v1
- Grafana: http://192.168.10.10:3000
- Alertmanager: http://192.168.10.10:9093
Mapping monitoring target:
- 192.168.10.11:9100 → WEB01
- 192.168.10.12:9100 → APP01
- 192.168.10.13:9182 → WIN01
- localhost:9090 → MON01 / Prometheus
- kết nối Prometheus API
- lấy live status/metrics
- nếu Prometheus chết thì Portal không được crash
- metrics hiện N/A
- hiện Monitoring Backend Unavailable
- Inventory / Audit / Job History vẫn mở được
Sau đó tạo webhook:

POST /api/alerts/webhook

Portal phải nhận alert từ Alertmanager và xử lý:
- firing
- resolved
- alertname
- instance
- job
- severity
- startsAt
- endsAt
Flow cuối cần đạt:

WEB01 down
→ Prometheus
→ InstanceDown
→ Alertmanager
→ Flask webhook
→ SQLite
→ Alerts UI

Portal gọi được Prometheus API trên 192.168.10.10:9090.
Portal hiển thị được trạng thái thật của:- WEB01
- APP01
- WIN01

Portal lấy được metrics cơ bản như CPU/RAM/Disk/Uptime hoặc ít nhất live status.
Khi Prometheus/MON01 unavailable, Portal vẫn chạy và hiện Monitoring Backend Unavailable / N/A, không crash.
Portal có webhook để nhận alert từ Alertmanager.
Khi Infra tạo sự cố thật, ví dụ stop Node Exporter trên WEB01:- Prometheus phát hiện DOWN
- InstanceDown firing
- Alertmanager gửi webhook
- Portal nhận alert
- lưu vào SQLite
- hiện trên Alerts UI

Khi WEB01 được bật lại:- alert chuyển resolved
- Portal cập nhật alert cũ thành Resolved, không tạo duplicate.

Build cho tôi đi
```

### Prompt 03 — 22/10/2026 17:37

```text
Tôi cần làm gì tiếp theo
```

### Prompt 04 — 22/10/2026 17:38

```text
Cho tôi link để mở pỏtal đi
```

### Prompt 05 — 22/10/2026 17:40

```text
Okok tắt đi
```

### Prompt 06 — 22/10/2026 19:22

```text
Tôi đã bật tailscale và cmd ròi, làm tiếp cho tôi đi
```

### Prompt 07 — 22/10/2026 19:28

```text
tài khoản của grafana là gì
```

### Prompt 08 — 22/10/2026 19:32

```text
down màu đỏ có số 1 làm sao để xem
```

### Prompt 09 — 22/10/2026 19:39

```text
Cái nào bị down toi muốn lấy log thì phải làm sao
```

### Prompt 10 — 22/10/2026 19:44

```text
Chốt lại, App không nên chỉ monitor “UP/DOWN”. Nó nên hiển thị theo 4 nhóm để nhìn vào biết máy chết hay chỉ service có vấn đề.
NhómApp cần hiển thịNguồn
Host statusOnline / Degraded / UnreachablePrometheus + probe
System metricsCPU, RAM, Disk, UptimeNode/Windows Exporter
Monitoring agentExporter UP/DOWNPrometheus up
Service healthWeb/App/Management service có sống khôngHTTP/TCP probe

Cụ thể cho từng máy:
- WEB01
  - Host status
  - CPU / RAM / Disk / Uptime
  - Node Exporter :9100
  - Nginx / HTTP :80
  - Docker nếu muốn mở rộng
- APP01
  - Host status
  - CPU / RAM / Disk / Uptime
  - Node Exporter :9100
  - Application/container HTTP :8080
  - Docker/container status sau này
- WIN01
  - Host status
  - CPU / RAM / Disk / Uptime
  - Windows Exporter :9182
  - WinRM :5985
  - Windows Service cụ thể sau này
- MON01
  - Prometheus backend reachable :9090
  - Alertmanager reachable :9093
  - Grafana :3000 chỉ cần admin xem, không cần Portal monitor Grafana như core service
Làm cho tôi đi
```

### Prompt 11 — 22/10/2026 19:56

```text
Tôi muốn build lại giao diện cho dashboard theo kiểu tương tự như mẫu, phải chi tiết nhưng dễ hiểu nhìn vào là biết cái gì status ra sao, real time dịch vụ nào đang down warning node như nào, tắt dịch vụ gì bên dashboard phải hiện biết liền real time. Nói chung càng chi tiết nhưng đơn giản khong quá cầu kỳ, dễ nhìn

Làm cho tôi đi
```

### Prompt 12 — 22/10/2026 20:11

```text
Tên góc trái OpsPortal đổi tên khác cho tôi đi
```

### Prompt 13 — 22/10/2026 20:15

```text
Cái nào đnag tắt và tắt cái gì đọc như thế nào
```

### Prompt 14 — 22/10/2026 20:26

```text
Tôi cần build lại dashboard nền sáng, càng dễ nhìn mọi thứ càng tốt. cái nào qua trọng thì nổi bật lên, nhìn vào là biết thông tin chi tiết đang tắt cái gì ra làm sao, đừng dư thừa quá nhiều, chuyên nghiệp hơn
```

### Prompt 15 — 22/10/2026 20:33

```text
Vẫn chưa đẹp, chưa nhìn rõ, tôi cần nhấn vào cái down được là hiện ra log luôn. Build lại cho tôi chuyên nghiệp hơn đi

- MON01 host metrics: 192.168.10.10:9100
- WEB01: 192.168.10.11:9100
- APP01: 192.168.10.12:9100
- WIN01: 192.168.10.13:9182
- Prometheus self-monitoring: localhost:9090
- localhost:9090 chỉ là metrics/service health của Prometheus
- 192.168.10.10:9100  là CPU/RAM/Disk/Uptime của chính MON01

192.168.10.10:9100 -> MON01
192.168.10.11:9100 -> WEB01
192.168.10.12:9100 -> APP01
192.168.10.13:9182 -> WIN01

kết quả mong muốn trên dashboard:
- MON01: CPU / RAM / Disk / Uptime
- WEB01: CPU / RAM / Disk / Uptime
- APP01: CPU / RAM / Disk / Uptime
- WIN01: CPU / RAM / Disk / Uptime
- Overall status: Healthy / Degraded / Unreachable
- Monitoring backend status riêng
```

### Prompt 16 — 22/10/2026 20:40

```text
Toi muốn chuyên nghiệp kiểu như này nhưng phải rõ ràng dễ nhìn thấy. làm lại đi
```

### Prompt 17 — 22/10/2026 20:49

```text
Sao bên kia tắt cái MON01 ròi mà bên toi khong nhận z
```

### Prompt 18 — 22/10/2026 20:54

```text
- MON01 host metrics: 192.168.10.10:9100
- WEB01: 192.168.10.11:9100
- APP01: 192.168.10.12:9100
- WIN01: 192.168.10.13:9182
- Prometheus self-monitoring: localhost:9090
- localhost:9090 chỉ là metrics/service health của Prometheus
- 192.168.10.10:9100  là CPU/RAM/Disk/Uptime của chính MON01

192.168.10.10:9100 -> MON01
192.168.10.11:9100 -> WEB01
192.168.10.12:9100 -> APP01
192.168.10.13:9182 -> WIN01

kết quả mong muốn trên dashboard:
- MON01: CPU / RAM / Disk / Uptime
- WEB01: CPU / RAM / Disk / Uptime
- APP01: CPU / RAM / Disk / Uptime
- WIN01: CPU / RAM / Disk / Uptime
- Overall status: Healthy / Degraded / Unreachable
- Monitoring backend status riêng

Đúng hết chưa
```

### Prompt 19 — 22/10/2026 21:00

```text
bong@mon01-server:/tmp$ curl -I http://localhost:3000
curl: (7) Failed to connect to localhost port 3000 after 0 ms: Couldn't connect to server
bong@mon01-server:/tmp$

Sao nó vẫn healthy trên cái mon01-server

sửa lại cho tôi
```

### Prompt 20 — 22/10/2026 21:14

```text
Có cần update gì lên github thì làm cho tôi đi
```

### Prompt 21 — 22/10/2026 21:18

```text
repo nhóm chứ
```

### Prompt 22 — 22/10/2026 21:28

```text
Hình ảnh test case
4 case
WEB01 – Nginx down
APP01 – Application container down
MON01 – Grafana down
WIN01 – down
Đẩy vào week03 đi
```

### Prompt 23 — 22/10/2026 21:36

```text
Phần application  của tôi merge vào main ròi đẩy vào nhánh app chứ, đẩy vào nhánh infa làm gì, sửa lại cho tôi
```

### Prompt 24 — 22/10/2026 21:51

```text
@c:\Users\Gia Bao\Downloads\week-02-application(1).docx Dựa vào mẫu này viết cho tôi báo cáo tuần 3 chi tiết y chang z link commit các kiểu đầy đủ
nội dung cần làm của tuần 3 này:
Chuẩn bị tích hợp Web Portal với Prometheus API.
Xây dựng service layer lấy dữ liệu monitoring.
Hiển thị trạng thái server và metrics thật trên Dashboard.
Chuẩn bị cấu trúc tích hợp Ansible.
Hoàn thiện xử lý lỗi và giao diện các module hiện tại.
Làm được gì nữa bổ sung thêm cho tôi

Nhớ là chi tiết như mẫu báo cáo của tuần 2
```

### Prompt 25 — 22/10/2026 22:01

```text
Mục đích: hỗ trợ phân tích yêu cầu tích hợp Prometheus, thiết kế service layer, PromQL, webhook Alertmanager, xử lý lỗi fail-closed, test pytest, giao diện dashboard và soạn báo cáo.
Nội dung AI hỗ trợ: đề xuất khung code và tài liệu; sinh viên tự lựa chọn giải pháp, tích hợp/chỉnh sửa trên lab thật (WEB01, APP01, WIN01, MON01), kiểm tra luồng nghiệp vụ, quản lý Git/GitHub (nhánh application và merge vào main) và chịu trách nhiệm về nội dung cuối cùng.

Cho tôi phần nội dung đi
```

### Prompt 26 — 22/10/2026 22:09

```text
Trong nhánh app của toi có phần docs-week03. Đẩy lên đó file báo cáo dạng md với file khai báo AI dạng md lun đi
```

### Prompt 27 — 22/10/2026 22:15

```text
Tắt đi
```

### Prompt 28 — 22/10/2026 22:18

```text
Tất cả nội dung nay tôi làm đẩy lên github hết chưa
```

### Prompt 29 — 23/10/2026 18:36

```text
@c:\Users\Gia Bao\Downloads\week-03-application.docx Nội dung bị AI hoá quá kể cả file dạng md lên git cũng khai báo là AI

GVHD yêu cầu như sau:
Báo cáo bị từ chối với 1 lý do: **thân báo cáo không phải do chính sinh viên viết**.

- Form khai báo ChatGPT hỗ trợ "… và soạn báo cáo" — tức phần soạn thảo báo cáo được khai là việc của AI.
- Thân bài đều tay theo một khuôn duy nhất cho cả hai thành viên: "Mục tiêu" → gạch đầu dòng → "Công việc" đánh số → khối **Minh chứng** + **Commit** → "**Trạng thái: COMPLETED**". Không có ngôi thứ nhất ở bất kỳ đâu, không kể gì về lỗi gặp phải và cách sửa, không có con số thực hành, không có chi tiết cá nhân nào — đặc trưng của văn bản do LLM viết theo khuôn, không phải giọng sinh viên viết lại từ quá trình làm thật.
- Bên phía repo, các commit trên nhánh application — kể cả commit thêm file báo cáo tiến độ tuần 3 — có đồng tác giả là AI agent (cursoragent).

Thầy nói rõ để các em không nhầm: nội dung kỹ thuật là thật (mọi IP, port, commit, link thầy đều kiểm được), việc dùng AI cho code có khai báo nên không sao. Điều chưa đạt là yêu cầu về văn phong: báo cáo tuần phải do sinh viên tự viết lại bằng giọng của mình, vì thầy cần đọc được các em đã hiểu và trải qua gì, chứ không phải đọc một bản tài liệu hoàn hảo.

III. Việc cần làm để nộp lại

1. Viết lại phần trình bày (các mục 1–4) bằng giọng của chính các em: mỗi người viết phần của mình, kể lại việc thực sự làm, lỗi gặp và cách xử lý, những gì nhìn thấy trên màn hình khi test thật (ví dụ: tắt Node Exporter trên WEB01 thì bao lâu sau cảnh báo chuyển Firing, webhook nhận được nội dung gì), kết quả lệnh test trả về ra sao. Viết như nhật ký làm việc, không viết như tài liệu sản phẩm.

Làm lại cho tôi bản word tui gửi đi
```

### Prompt 30 — 23/10/2026 18:44

```text
1.Hoàn thành tích hợp Prometheus API. Portal trên laptop gọi http://192.168.10.10:9090 (đường đi laptop → Tailscale → MGMT01 → MON01). PrometheusClient bọc instant query, range query, list alerts và /-/healthy; timeout mặc định 3 giây; token không bị lộ trong thông báo lỗi. Biến cấu hình: PROMETHEUS_BASE_URL, PROMETHEUS_TIMEOUT_SECONDS.
2.Hoàn thành service layer monitoring. app/services/prometheus.py gọi API; app/services/metrics.py gom PromQL theo host Linux (node_*) và Windows (windows\_*); app/services/inventory.py map 192.168.10.11:9100 → WEB01, 192.168.10.12:9100 → APP01, 192.168.10.13:9182 → WIN01, 192.168.10.10:9100 → MON01. Metric host MON01 lấy từ Node Exporter :9100, không nhầm với Prometheus :9090. :9090 chỉ dùng làm Monitoring Backend / service health.
3.Hoàn thành Dashboard live. Bốn nhóm thông tin: (1) Host status Healthy / Degraded / Unreachable; (2) CPU, Memory, Disk, Uptime; (3) exporter UP/DOWN; (4) probe dịch vụ — WEB01 Nginx :80, APP01 App :8080, WIN01 WinRM :5985, MON01 Prometheus :9090, Alertmanager :9093, Grafana :3000. Trang poll JSON /dashboard/snapshot khoảng 5 giây. Bấm service DOWN mở event log (/dashboard/events/<host>) gồm probe, alert, audit và job liên quan.
4.Hoàn thành xử lý lỗi fail-closed. Khi Prometheus/MON01 không trả lời: dashboard HTTP 200, metrics N/A, Monitoring Backend Down/Unavailable, host Unreachable; Inventory, Alerts, Jobs, Audit vẫn mở. pytest phủ timeout, malformed payload, webhook và mapping instance.
5.Chuẩn bị cấu trúc Ansible, chưa chạy playbook lên lab. Executor mặc định vẫn là mock. AnsibleRunnerExecutor trả về thất bại có kiểm soát (“Real Ansible execution is disabled in MVP”). Allow-list: restart_service, restart_container, disk_cleanup tương ứng automation/ansible/playbooks/*.yml. Server lab có automation_group linux_web / linux_app / windows_app / linux_mon. AUTO_REMEDIATION_ENABLED=false.
6.Bổ sung Alertmanager webhook POST /api/alerts/webhook (CSRF exempt). Payload map instance 192.168.10.11:9100 → WEB01, lưu SQLite, chống trùng fingerprint, cập nhật firing → resolved không tạo bản ghi mới. Audit: alert.received, alert.resolved, prometheus.unavailable. Có script docs/week03/scripts/send-test-webhook.ps1 và mẫu receiver alertmanager-webhook.yml.
7.Làm mới giao diện Operations Portal (dark, contrast cao): KPI Total/Healthy/Degraded/Unreachable, Alerts overview, Service status, thanh CPU/RAM/Disk. Seed lab đúng bốn máy WEB01, APP01, WIN01, MON01. Tài liệu tuần 3 theo cây application/docs/week03/ (setup, configs, scripts, tests, screenshots).
8.Chụp evidence bốn test case trên lab: WEB01 Nginx down (host Degraded, exporter UP, Nginx :80 DOWN); APP01 container down (App :8080 DOWN); MON01 Grafana :3000 down; WIN01 Unreachable (:9182 và WinRM :5985 không kết nối).

Sửa lại văn phong ngôn ngữ tự nhiên học thuật đơn giản
```

### Prompt 31 — 23/10/2026 18:58

```text
Công việc được phân công
· Chuẩn bị tích hợp Web Portal với Prometheus API: cấu hình endpoint, timeout, token (nếu có) và kiểm tra portal vẫn chạy khi Prometheus chưa sẵn sàng hoặc mất kết nối.
· Xây dựng service layer lấy dữ liệu monitoring: PromQL instant query, health check, ánh xạ instance lab (WEB01, APP01, WIN01, MON01) sang inventory SQLite.
· Hiển thị trạng thái server và metrics thật trên Dashboard: CPU, RAM, Disk, Uptime, exporter UP/DOWN và probe HTTP/TCP của dịch vụ trên từng host.
· Chuẩn bị cấu trúc tích hợp Ansible: giữ mock executor mặc định; giữ playbook allow-list, automation_group theo host và adapter AnsibleRunnerExecutor chưa spawn process lên máy thật.
· Hoàn thiện xử lý lỗi và giao diện các module hiện tại: fail-closed N/A, Monitoring Backend Down, RBAC giữ nguyên, Alerts/Jobs/Audit vẫn mở khi monitoring chết.
Kết quả thực hiện
· Portal trên laptop đã gọi được Prometheus API tại http://192.168.10.10:9090. Đường đi là laptop qua Tailscale tới MGMT01, rồi tới MON01. PrometheusClient thực hiện instant query, range query, lấy danh sách cảnh báo và kiểm tra. Thời gian chờ mặc định là 3 giây. Nếu có token, token không xuất hiện trong thông báo lỗi. Hai biến cấu hình dùng cho phần này là `PROMETHEUS_BASE_URL` và `PROMETHEUS_TIMEOUT_SECONDS`.

· File metrics gom PromQL riêng cho Linux (node) và Windows (windows). Các target được gắn với đúng máy: 192.168.10.11:9100 là WEB01, 192.168.10.12:9100 là APP01, 192.168.10.13:9182 là WIN01, 192.168.10.10:9100 là MON01. CPU, RAM, Disk và Uptime của MON01 lấy từ Node Exporter cổng 9100. Cổng 9090 chỉ dùng để biết Prometheus còn hoạt động.

· Chỉnh sửa dashboard hiển thị được bốn nhóm thông tin. Nhóm một là trạng thái host: Healthy, Degraded hoặc Unreachable. Nhóm hai là CPU, Memory, Disk và Uptime. Nhóm ba là exporter UP hoặc DOWN. Nhóm bốn là probe dịch vụ: Nginx cổng 80 trên WEB01, ứng dụng cổng 8080 trên APP01, WinRM cổng 5985 trên WIN01, Prometheus cổng 9090, Alertmanager cổng 9093 và Grafana cổng 3000 trên MON01. Trang sẽ reset khoảng 5 giây một lần. Bấm một dịch vụ đang DOWN thì mở event log gồm kết quả probe, cảnh báo, audit và job liên quan.

· Khi Prometheus hoặc MON01 không trả lời, portal vẫn mở được. Dashboard trả về HTTP 200, số liệu hiện N/A, Monitoring Backend hiện Down, host hiện Unreachable. Các trang Inventory, Alerts, Jobs và Audit vẫn dùng bình thường. Phần pytest có các trường hợp timeout, dữ liệu Prometheus sai định dạng, webhook và ánh xạ instance.

· Phần Ansible mới dựng khung, chưa chạy playbook trên lab. Executor mặc định vẫn là mock data trả về lỗi có chủ đích, với nội dung "Real Ansible execution is disabled in MVP". Ba hành động được phép là restart_service, restart_container và disk_cleanup.

· Portal nhận cảnh báo từ Alertmanager. Route này được miễn CSRF. Instance 192.168.10.11:9100 được gắn với WEB01, rồi lưu vào SQLite. Cùng một fingerprint thì không tạo bản ghi mới. Khi cảnh báo hết, trạng thái chuyển từ firing sang resolved. Audit ghi alert.received, alert.resolved và prometheus.unavailable.

· Giao diện Operations Portal được làm lại nền tối, dễ đọc hơn nhìn vào là biết đang trạng thái như thế nào. Trang có các ô Total, Healthy, Degraded, Unreachable, phần Alerts overview, Service status và thanh CPU, RAM, Disk. Dữ liệu mẫu đúng bốn máy WEB01, APP01, WIN01 và MON01.

· Bốn ca test đã được chụp trên lab. WEB01 tắt Nginx: host Degraded, exporter vẫn UP, Nginx cổng 80 DOWN. APP01 tắt container: App cổng 8080 DOWN. MON01 tắt Grafana: cổng 3000 DOWN. WIN01 tắt máy: Unreachable, cổng 9182 và WinRM cổng 5985 không kết nối được.

Khai báo sử dụng AI
Công cụ AI: Cursor (Grok), dùng trong quá trình lập trình.
Mục đích: hỗ trợ phân tích yêu cầu tích hợp Prometheus, thiết kế service layer, PromQL, webhook Alertmanager, xử lý lỗi fail-closed, test pytest, giao diện dashboard.
Nội dung AI hỗ trợ:
AI hỗ trợ đề xuất cách gọi Prometheus HTTP API từ Flask (instant query, health /-/healthy, timeout, không lộ token trong thông báo lỗi) và tách Monitoring Backend :9090 khỏi metric host MON01 lấy từ Node Exporter :9100.
AI hỗ trợ thiết kế service layer: PrometheusClient, inventory mapping WEB01/APP01/WIN01/MON01, PromQL Linux (node_cpu_seconds_total, node_memory_*, node_filesystem_*, node_boot_time_seconds) và Windows (windows_cpu_time_total, windows_cs_physical_memory_bytes, windows_logical_disk_*, windows_os_start_time), cộng probe HTTP/TCP cho Nginx :80, App :8080, WinRM :5985, Prometheus :9090, Alertmanager :9093, Grafana :3000.
AI hỗ trợ đề xuất trạng thái host theo bốn nhóm trên Dashboard: Healthy/Degraded/Unreachable; CPU/RAM/Disk/Uptime; exporter UP/DOWN; service probe. Gợi ý poll /dashboard/snapshot và event log /dashboard/events/<host> khi bấm service DOWN.
AI hỗ trợ khung webhook Alertmanager POST /api/alerts/webhook: CSRF exempt, map instance 192.168.10.11:9100 về WEB01, chống trùng fingerprint, cập nhật firing thành resolved, ghi audit alert.received / alert.resolved / prometheus.unavailable.
AI hỗ trợ hướng xử lý lỗi fail-closed: Prometheus timeout hoặc malformed thì dashboard vẫn HTTP 200, metrics N/A, Monitoring Backend Down, Inventory/Alerts/Jobs/Audit vẫn mở. Gợi ý test pytest cho Prometheus, probe, webhook, inventory và trang dashboard.
AI hỗ trợ gợi ý cấu trúc Ansible (mock executor mặc định, AnsibleRunnerExecutor chưa spawn process, allow-list restart_service / restart_container / disk_cleanup, AUTO_REMEDIATION_ENABLED=false) và bản nháp giao diện Operations Portal.
Phần sinh viên tự thực hiện: lựa chọn giải pháp, tích hợp và chỉnh sửa mã trên lab thật (WEB01, APP01, WIN01, MON01), chạy portal trên laptop qua Tailscale, kiểm tra luồng nghiệp vụ (Nginx down, container down, Grafana down, WIN01 down), tự chụp evidence, quản lý Git/GitHub (nhánh application và merge vào main) và chịu trách nhiệm về mã nguồn, kết quả kiểm thử và nội dung báo cáo cuối cùng.

Tôi cần viết lại văn phong ngôn ngữ tự nhiên học thuật ngắn gọn như là nhật ký các việc tôi đã làm để giáo viên đọc được
```

### Prompt 32 — 23/10/2026 19:16

```text
@c:\Users\Gia Bao\Downloads\week-03-application.docx Đẩy lên lại cho tôi mục docs week3 dạng file md và xoá file bao-cao-tuan-3 md kia đi
Trong file week-03-application.docx, câu bị bắt là mục đích AI: "… và soạn báo cáo". Câu đó đang khai phần viết báo cáo là việc của AI. File khai-bao-ai.md trên nhánh application cũng ghi y vậy. Xóa cụm "soạn báo cáo" ở cả hai chỗ, và chỉ giữ phần AI hỗ trợ code. đặt tên lại cho file khai-bao-ai là ai-usage
Làm cho tôi đi
```

## Nội dung AI hỗ trợ

- Đề xuất kiến trúc tích hợp Prometheus API với Flask.
- Xây dựng service layer và các truy vấn PromQL.
- Đề xuất cơ chế ánh xạ monitoring target.
- Hỗ trợ xây dựng Live Dashboard.
- Đề xuất Alertmanager Webhook và cơ chế chống trùng alert.
- Hỗ trợ xử lý khi Monitoring Backend không khả dụng.
- Đề xuất cấu trúc Ansible Executor và các test case.
- Hỗ trợ tổ chức tài liệu, chỉnh sửa cách trình bày báo cáo và quản lý GitHub.

## Phần sinh viên tự thực hiện

- Lựa chọn giải pháp và chỉnh sửa mã nguồn.
- Chạy Operations Portal trên laptop thông qua Tailscale.
- Kiểm thử trên WEB01, APP01, WIN01 và MON01.
- Kiểm tra các trường hợp dịch vụ và máy chủ ngừng hoạt động.
- Thu thập hình ảnh và kết quả kiểm thử thực tế.
- Quản lý nhánh application và merge vào main.

## Xác nhận sử dụng AI

Sinh viên xác nhận các prompt trên là những yêu cầu đã gửi cho Cursor trong tuần 3. Sinh viên chịu trách nhiệm về mã nguồn, kết quả kiểm thử và nội dung báo cáo.

Nhật ký được tổng hợp từ tài liệu gốc, không bao gồm toàn bộ phản hồi của AI. Các prompt liên quan đến hỗ trợ viết và chỉnh sửa báo cáo được giữ lại để phản ánh đầy đủ phạm vi sử dụng AI.

## Tài liệu liên quan

https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/main/application/docs/week03

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

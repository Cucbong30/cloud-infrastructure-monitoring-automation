Nhật ký AI Application – Tuần 1
- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian các prompt: 2026-10-06 23:55 đến 2026-10-14 21:35
- Số prompt: 23
- Nguồn: Week01-Application-AI.docx, do thành viên Application cung cấp và khai báo trích từ lịch sử Cursor.
Phạm vi sử dụng
Dựng portal Flask MVP: đăng nhập, inventory, dashboard, alerts, jobs, audit, tài liệu kiến trúc và báo cáo tuần 1.
Prompt đã sử dụng
Prompt 01 — 2026-10-06 23:55
# Cloud Infrastructure Operations Portal — Kế hoạch triển khai MVP
 
## Tóm tắt
 
Xây dựng Flask portal chạy bằng Python 3.11 venv, giao diện Bootstrap tiếng Anh và SQLite. Portal gồm Login/RBAC, Dashboard, Server Inventory, Alerts, Automation Jobs, Audit Log và prototype auto-remediation.
 
Prometheus, Grafana, Ansible, PowerShell, Shell và Azure được cô lập qua adapter. Portal vẫn chạy bình thường khi các dịch vụ ngoài chưa tồn tại. Automation mặc định sử dụng mock/dry-run và không thực thi lệnh thật.
 
## Kiến trúc và module
 
```mermaid
flowchart LR
    Browser --> Flask[Flask Portal]
    Flask --> SQLite[(SQLite)]
    Flask --> PromClient[Prometheus Client]
    PromClient -. HTTP API .-> Prometheus
    Flask --> Automation[Automation Service]
    Automation --> Mock[Mock Executor]
    Automation -. future .-> Ansible[Ansible Runner]
    Automation -. future .-> PS[PowerShell]
    Automation -. future .-> Shell[Shell]
    Alerts[Alert Service] --> Remediation[Remediation Policy]
    Remediation --> Automation
    Flask -. link/embed .-> Grafana
```
 
- Dùng application factory, SQLAlchemy, Flask-Migrate, Flask-Login và Flask-WTF.
- Blueprints: `auth`, `dashboard`, `servers`, `alerts`, `automation`, `audit`.
- Role: `viewer`, `operator`, `admin`.
- Viewer chỉ đọc; operator được acknowledge alert/chạy job; admin được quản lý inventory và toàn bộ thao tác.
- Các trang: Login, Dashboard, Server List, Server Detail, Alert List, Automation Jobs, Audit Log.
- Route chính: `/login`, `/dashboard`, `/servers`, `/servers/<id>`, `/alerts`, `/automation`, `/audit`, `/healthz`.
 
## SQLite schema và mock data
 
Database nằm tại `instance/portal.db`, quản lý bằng SQLAlchemy/Alembic. Bật SQLite foreign keys; user và server sử dụng soft-deactivate để giữ lịch sử.
 
### Schema
 
- `users`
  - `id` INTEGER PK
  - `username` VARCHAR(80), unique, not null
  - `password_hash` VARCHAR(255), not null
  - `role` VARCHAR(20), check `admin/operator/viewer`
  - `is_active` BOOLEAN, default true
  - `last_login_at`, `created_at` DATETIME UTC
 
- `servers`
  - `id` INTEGER PK
  - `name` VARCHAR(120), unique, not null
  - `hostname`, `ip_address`, `environment`
  - `os_type`, check `linux/windows`
  - `status`, check `online/warning/down/maintenance/unknown`
  - `monitoring_target`, `automation_group`
  - `azure_resource_id`, nullable
  - `is_active`, `last_seen_at`, `created_at`, `updated_at`
  - Index theo `status`, `environment`, `os_type`
 
- `alerts`
  - `id` INTEGER PK
  - `server_id` FK → `servers.id`, nullable với `SET NULL`
  - `acknowledged_by` FK → `users.id`, nullable với `SET NULL`
  - `fingerprint`, `alert_name`, `category`, `source`
  - `severity`, check `critical/warning/info`
  - `status`, check `firing/acknowledged/resolved`
  - `summary`, `description`
  - `starts_at`, `acknowledged_at`, `resolved_at`, `created_at`
  - Index theo `fingerprint`, `status`, `severity`, `server_id`
  - Alert sync được upsert ở service layer theo fingerprint; alert đã resolved có thể xuất hiện lại ở lần phát sinh mới.
 
- `automation_jobs`
  - `id` INTEGER PK
  - `server_id` FK → `servers.id`, nullable với `SET NULL`
  - `alert_id` FK → `alerts.id`, nullable với `SET NULL`
  - `requested_by` FK → `users.id`, nullable với `SET NULL`
  - `trigger_source`, check `manual/remediation/system`
  - `executor`, check `mock/ansible/powershell/shell`
  - `action_key`, `parameters_json`
  - `status`, check `queued/running/succeeded/failed/canceled`
  - `exit_code`, `output_excerpt`
  - `started_at`, `finished_at`, `created_at`
  - Index theo `status`, `server_id`, `alert_id`, `created_at`
 
- `audit_logs`
  - `id` INTEGER PK
  - `user_id` FK → `users.id`, nullable với `SET NULL`
  - `action`, `resource_type`, `resource_id`
  - `details_json`, `ip_address`, `created_at`
  - Index theo `user_id`, `action`, `resource_type`, `created_at`
  - Không cung cấp chức năng sửa/xóa audit log qua UI.
 
### Mock data
 
Tạo CLI idempotent `flask seed-demo`. Password demo lấy từ `DEMO_USER_PASSWORD`, không hard-code trong source.
 
- 3 users: `admin`, `operator`, `viewer`.
- 6 servers:
  - 3 Linux local: web, database, worker.
  - 2 Windows: application server và IIS.
  - 1 Linux Azure VM với `azure_resource_id` mẫu.
  - Phân bố trạng thái online, warning, down, maintenance và unknown.
- 7 alerts:
  - `service_down`, `container_down`, `disk_high`.
  - Có đủ critical/warning/info và firing/acknowledged/resolved.
- 8 automation jobs:
  - Manual và remediation.
  - Có queued, running, succeeded và failed.
  - Dùng mock executor nhưng có bản ghi executor tương lai để minh họa UI.
- Khoảng 12 audit records cho login, acknowledge alert, tạo job và cập nhật server.
- Seed chạy lại sẽ update dữ liệu demo theo natural key, không nhân bản record.
 
## Tích hợp Prometheus
 
Tạo `PrometheusClient` dùng một `requests.Session` với cấu hình:
 
- `PROMETHEUS_BASE_URL`
- `PROMETHEUS_TIMEOUT_SECONDS`, mặc định 3 giây
- `PROMETHEUS_BEARER_TOKEN`, tùy chọn
- `PROMETHEUS_VERIFY_SSL`, mặc định true
 
Interface:
 
```python
health() -> IntegrationStatus
instant_query(query: str, time: datetime | None) -> QueryResult
range_query(query: str, start: datetime, end: datetime, step: str) -> QueryResult
list_alerts() -> list[PrometheusAlert]
```
 
Endpoint Prometheus sử dụng:
 
- `GET /-/healthy`
- `GET /api/v1/query`
- `GET /api/v1/query_range`
- `GET /api/v1/alerts`
 
Nguyên tắc xử lý:
 
- PromQL được định nghĩa trong service/config, không nhận raw query từ browser.
- Dashboard gọi instant/range query qua client để lấy availability, CPU, memory và disk.
- Alert sync chuẩn hóa label/annotation Prometheus thành model `Alert`.
- Timeout, connection error hoặc response sai định dạng trả về trạng thái `unavailable`; trang vẫn render với `N/A`.
- Token không được ghi log hoặc lưu trong SQLite.
- Thêm CLI `flask sync-prometheus-alerts` để kiểm thử đồng bộ thủ công; scheduler/polling nền nằm ngoài MVP.
 
## Trigger Ansible và automation contract
 
Tạo interface chung:
 
```python
class AutomationExecutor:
    def execute(job, server, action_definition) -> ExecutionResult:
        ...
```
 
`ExecutionResult` gồm `success`, `exit_code`, `output`, `started_at`, `finished_at`.
 
Các executor:
 
- `MockExecutor`: triển khai trong MVP, mô phỏng success/failure và không thay đổi máy đích.
- `AnsibleRunnerExecutor`: khung tích hợp tương lai bằng `ansible-runner`.
- `PowerShellExecutor` và `ShellExecutor`: chỉ có interface/config placeholder trong MVP.
 
Luồng trigger:
 
1. Route hoặc remediation service tạo job ở trạng thái `queued`.
2. `AutomationService.dispatch(job_id)` kiểm tra RBAC, server và action allow-list.
3. Job chuyển sang `running`.
4. Chọn executor từ `AUTOMATION_EXECUTOR`, mặc định `mock`.
5. Executor trả `ExecutionResult`.
6. Job chuyển sang `succeeded` hoặc `failed`, lưu output đã giới hạn độ dài.
7. Ghi audit record cho request và kết quả.
 
Action allow-list:
 
- `restart_service`
- `restart_container`
- `disk_cleanup`
 
Mỗi action ánh xạ cố định tới playbook tương lai, ví dụ `automation/ansible/playbooks/restart_service.yml`. UI chỉ gửi `action_key` và tham số đã khai báo như service/container name; không nhận command hoặc playbook path tùy ý.
 
Ansible tương lai:
 
- Chạy trên Linux/WSL hoặc control node riêng vì máy Windows hiện chưa có Ansible.
- Inventory lấy từ `automation_group`/server metadata.
- Secrets lấy từ environment, Ansible Vault hoặc external secret store.
- `ansible-runner` nhận `private_data_dir`, inventory, playbook và allow-listed `extravars`.
- HTTP request hiện dispatch mock inline; contract `dispatch(job_id)` được giữ ổn định để sau này chuyển sang queue worker mà không đổi route/UI.
 
## Auto-remediation prototype
 
- Mapping `service_down → restart_service`.
- Mapping `container_down → restart_container`.
- Mapping `disk_high → disk_cleanup`.
- `AUTO_REMEDIATION_ENABLED=false` mặc định.
- Khi bật, alert mới được chuyển cho `RemediationService`; alert không khớp policy chỉ được lưu.
- Chống tạo trùng job dựa trên `alert_id + action_key` khi đã có job queued/running/succeeded.
- `disk_cleanup` luôn dry-run trong MVP.
- Kết quả remediation được liên kết ngược tới alert và xuất hiện trong audit log.
 
## Bảo mật cơ bản
 
- Hash password bằng Werkzeug.
- CSRF cho mọi form thay đổi dữ liệu.
- Session cookie `HttpOnly`, `SameSite=Lax`; `Secure` bật trong production.
- Secret key, integration tokens và demo password lấy từ `.env`.
- RBAC kiểm tra ở server-side, không chỉ ẩn nút trên giao diện.
- Validate IP/hostname và tham số automation.
- Không lưu credential SSH/WinRM/Azure trong database.
- Giới hạn output job để tránh làm phình SQLite hoặc lộ secret.
 
## Kiểm thử và tiêu chí hoàn thành
 
- Migration tạo đủ bảng, FK, constraint và index trên database trống.
- Seed command chạy hai lần không sinh bản ghi trùng.
- Login/logout và ba role hoạt động đúng.
- Viewer bị từ chối khi gọi mutation endpoint; operator/admin có quyền tương ứng.
- Tất cả trang hoạt động khi Prometheus và Ansible không tồn tại.
- Mock Prometheus response được parse đúng; timeout và malformed response hiển thị `N/A`.
- Alert sync cập nhật alert đang tồn tại và resolve đúng trạng thái.
- Mock job đi qua `queued → running → succeeded/failed`.
- Alert remediation tạo đúng một job và ghi audit log.
- Raw command, playbook path hoặc action ngoài allow-list bị từ chối.
- Test dùng SQLite tạm và mock HTTP; không phụ thuộc Cloud hoặc server thật.
 
## Mặc định đã chốt
 
- Python 3.11 qua `py -3.11`; không dùng Python 3.7 đang là lệnh `python` mặc định.
- Chạy local bằng venv, chưa bổ sung Docker Compose.
- UI Bootstrap bằng tiếng Anh.
- SQLite là database MVP; schema vẫn tương thích để chuyển sang PostgreSQL sau này.
- Automation luôn mock/dry-run ở bản đầu.
- Grafana chỉ có configured external link hoặc placeholder embed.
- Azure là metadata/integration placeholder, không phải điều kiện để portal hoạt động.
Prompt 02 — 2026-10-06 23:57
Cloud Infrastructure Operations Portal MVP
 
Implement the plan as specified, it is attached for your reference. Do NOT edit the plan file itself.
 
To-do's from the plan have already been created. Do not create them again. Mark them as in_progress as you work, starting with the first one. Don't stop until you have completed all the to-dos.
Prompt 03 — 2026-10-07 00:20
Tài khoản và mật khẩu là gì
Prompt 04 — 2026-10-12 21:42
**Đã Bổ Sung**
- Application Architecture Diagram: `docs/application-architecture.md:1`
- ERD Mermaid: `docs/erd.md:1`
- UI Wireframe cho login, dashboard, server list và vận hành: `docs/ui-wireframes.md:1`
- Kế hoạch Prometheus + Ansible, gồm rollout, rollback và acceptance checks: `docs/prometheus-ansible-integration-plan.md:1`
- Thêm liên kết tài liệu vào `README.md:7`.
 
**Kiểm Tra**
- `git diff --check` không báo lỗi.
- Tài liệu nêu đúng trạng thái hiện tại: Prometheus đã có adapter, Ansible vẫn là executor placeholder an toàn.
Prompt 05 — 2026-10-12 21:44
Application Architecture Diagram
ERD
UI Wireframe
Flask skeleton chạy được
SQLite schema
Mock dashboard/server list
Kế hoạch tích hợp Prometheus + Ansible
Những cái này dự án của toi đã đủ chưa, bổ sung
 
Login được
↓
Server Inventory CRUD được
↓
Dashboard hiện dữ liệu
↓
Alerts page chạy
↓
Automation Jobs page chạy
↓
SQLite lưu dữ liệu
Thực hiện đi
Prompt 06 — 2026-10-12 21:50
Đã thực hiện từ plan qua build chưa
Prompt 07 — 2026-10-12 21:51
Giờ tôi muốn mở thì sao cho tôi đường link để chạy đi
Prompt 08 — 2026-10-12 21:53
Tôi cần list ra những thứ đã làm được ra word để làm báo cáo tuần có hình ảnh luôn
Prompt 09 — 2026-10-12 22:40
Tắt đi cho tôi
Prompt 10 — 2026-10-14 19:38
Toi đã push dự án lên github ròi, toi đã làm thêm phần mới thì có cần update push commit gì lại khong, hướng dẫn chi tiết cho tôi
Prompt 11 — 2026-10-14 19:48
Tôi được add vào group chung trên github
Toi cần làm là push phần application
 
app/
├── app.py
├── routes/
├── services/
├── templates/
├── static/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── tests/
└── README.md
 
docs/
├── application-architecture.drawio
├── database-erd.drawio
└── wireframe/
Hướng dẫn tôi làm đi
Prompt 12 — 2026-10-14 20:01
Ròi sao nữa tôi làm gì tiếp theo
Prompt 13 — 2026-10-14 20:05
Tôi muốn xoá cái giabao application đó để push lại vào cái application được tạo sẵn thì phải làm sao
Prompt 14 — 2026-10-14 20:07
Rồi cho toi lại các bước làm chi tiết đi
Prompt 15 — 2026-10-14 20:10
đúng chưa
Prompt 16 — 2026-10-14 20:11
Có cần làm gì thêm khong
Prompt 17 — 2026-10-14 20:19
@c:\Users\Gia Bao\Downloads\KLTN báo cáo tuần 1.docx 
Đọc file này và cho tôi 1 cái báo cáo giống như z dựa trên những cái mà tôi đã làm cho tuần 1
 
Application Architecture Diagram
ERD
UI Wireframe
Flask skeleton chạy được
SQLite schema
Mock dashboard/server list
Kế hoạch tích hợp Prometheus + Ansible
 
Chốt module app: Login, Dashboard, Server Inventory, Alerts, Automation Jobs.
Vẽ Application Architecture Diagram.
Thiết kế database/ERD.
Làm wireframe giao diện.
Tạo project Flask skeleton.
Tạo SQLite schema.
Chuẩn bị mock data.
Chốt cách app gọi Prometheus API và trigger Ansible sau này.
 
thiết kế app + chuẩn bị khung tích hợp, chưa cần làm chức năng thật sâu.
6 phần:
- Chốt module app
  - Login
  - Dashboard
  - Server Inventory
  - Alerts
  - Automation Jobs
  - Audit Log cơ bản
- Vẽ Application Architecture Diagram
  - Browser → Flask → SQLite
  - Flask → Prometheus API
  - Flask → Ansible
  - User roles → Portal
- Thiết kế database/ERD
  - users
  - servers
  - alerts
  - automation_jobs
  - audit_logs
  - Xác định PK/FK và quan hệ
- Làm wireframe UI
  - Dashboard
  - Server list
  - Server detail
  - Alert list
  - Automation job page
  - Login
  - Chỉ cần Figma/draw.io/HTML mock đơn giản
- Tạo Flask project skeleton
Prompt 18 — 2026-10-14 20:46
Toi muốn mở cái app lên
Prompt 19 — 2026-10-14 20:50
https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/application/application/docs 
Phần này đang bị tiếng anh, tôi muốn thành tiếng việt thì phải làm sao hướng dẫn tôi làm
Prompt 20 — 2026-10-14 20:52
Làm cho tôi luôn đi toi muốn nào tiếng anh thì thành tiếng việt hết
Prompt 21 — 2026-10-14 20:55
Tắt portal cho tôi đi
Prompt 22 — 2026-10-14 21:24
@c:\Users\Gia Bao\Downloads\week-01-application.docx Push này lên github phần này cho tôi
https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/docs/weekly
Prompt 23 — 2026-10-14 21:35
Sửa lại cho tôi phần vừa push lên trình bày giống file https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/docs/weekly/week-01-infa%20.md
Phần em tự làm
Em tự chốt phạm vi MVP, tự chạy portal trên máy, tự đẩy mã lên GitHub và tự chịu trách nhiệm về mã nguồn cùng bài báo cáo tuần 1.
Xác nhận
Em xác nhận các prompt ở trên là các yêu cầu em đã gửi cho Cursor trong tuần này. Em đã đọc kết quả, tự sửa khi cần, tự chạy lab và tự chịu trách nhiệm về mã nguồn, kết quả kiểm tra và bài báo cáo. AI không thay em nghiệm thu.
Ngày lập nhật ký: 17/12/2026
Người lập: Nguyễn Thế Gia Bảo

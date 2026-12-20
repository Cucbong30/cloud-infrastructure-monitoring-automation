# Báo cáo Tuần 13

Nguyễn Thế Gia Bảo – Application / Integration

## Công việc được phân công

- Chạy Bandit và pip-audit, xử lý phát hiện còn lại, viết coding convention và báo cáo phân tích tĩnh.
- Đo độ phủ bằng pytest-cov, bổ sung test còn thiếu, không viết lại test cũ. Tổng hợp test plan, kết quả và defect list.
- Phân biệt Container Down với Docker Service Down. Phân biệt Monitoring Backend Down với máy chủ thật sự Down.
- Tạo GitHub Actions: cài dependency, phân tích tĩnh, quét thư viện, secret scan, pytest, build, deploy, health check. Bước bắt buộc fail thì không deploy.
- Xuất MTTD, MTTR, tỷ lệ remediation thành công và tỷ lệ auto từ database. Đo thêm một buổi Manual và Auto trên WEB01.
- Chuẩn bị UAT theo Viewer, Operator, Admin. Không điền số khi chưa có người dùng thật.
- Việc thầy giao sau tuần 12: thu số liệu 24 giờ cho M05, tìm nguyên nhân SSH AZURE01, sửa phân loại INC-111 rồi kiểm thử lại.

## Kết quả thực hiện

Giờ dưới đây là giờ portal, đã cộng bảy tiếng. Lab đo Manual và Auto chạy tối 20/12 trên `http://localhost:5000`. Phần chất lượng mã và pipeline làm từ 17/12 đến 20/12.

### INC-111 và phân loại Docker

INC-111 mở 16/12 19:49 trên APP01, action `restart_docker_service`, vẫn OPEN, reason `verification_failed`. Em không viết lại incident này và không gọi các job cũ là success.

Job 132 đến 136 đều exit code 2, final VERIFICATION_FAILED. Stdout job 132: task Restart Docker service changed, task Wait for Docker service ok, task Verify app01-web container is running failed. Docker đã active, container vẫn không chạy. Chọn Restart Docker là sai khi lỗi thật là container Exited.

Logic hiện tại nằm ở `docker_service_active` và `resolve_plan`. App `:8080` down mà Docker còn active thì action là `restart_container`, risk LOW. Docker inactive thì action là `restart_docker_service`, risk MEDIUM, chỉ tạo approval.

Tối 20/12 em chạy lại hai test: `test_app_down_keeps_the_container_action_when_docker_is_active` và `test_app_down_selects_docker_only_when_the_service_is_inactive`. Kết quả 2 passed, 3.45 giây.

Lần chạy thật sau khi đổi logic là job 137, 16/12 20:08, AUTO `restart_container`, incident 112, verification passed, Application HTTP 200, 202 ms, INC-112 resolved. Tối 20/12 em không tạo lại sự cố container trên APP01. Lúc 21:00 SSH APP01 và SSH MON01 từ laptop đều timeout, nên không có lần restart container mới. INC-111 giữ nguyên lịch sử.

### SSH AZURE01

Từ 20:06 tối 20/12, audit ghi AZURE01 Nginx :80 is down. 20:07 portal ghi AZURE01 management channel SSH :22 is down. INC-118 mở, không có job, playbook không chạy. Đến 20:59 incident vẫn bị blocked với câu SSH or WinRM was down. Trong cùng khoảng đó job 140, 141, 142 và 145 trên WEB01 vẫn SUCCESS, nên MON01 lúc đó còn SSH được.

21:00 laptop vẫn ping được 8.8.8.8, 29 ms. Cùng lúc đó:

| Đích | Kết quả từ laptop |
| --- | --- |
| `20.243.24.91` ping | 4/4 timeout |
| `20.243.24.91:22` | timeout khoảng 3 giây |
| `20.243.24.91:80` | timeout khoảng 3 giây |
| `20.243.24.91:9100` | 4/4 timeout trong lần đo trước đó |
| `192.168.10.10:22` | timeout |
| `192.168.10.11:22` | timeout |
| `http://127.0.0.1:5000/healthz` | `{"database":"ok","status":"ok"}` |

SSH MON01 lúc 21:00 báo `Connection timed out`. Em không đọc lại được cổng AZURE01 từ controller. Em không mở Azure Portal và không đổi NSG.

Nguyên nhân lần này rộng hơn một cổng SSH chậm. AZURE01 không trả lời ping, SSH, HTTP và Node Exporter, trong khi laptop vẫn ra Internet được. Portal đã ghi cả Nginx down lẫn SSH down từ 20:06. Đó là máy hoặc đường public của máy không trả lời, không phải chỉ riêng TCP 22. Đến 21:00 laptop cũng mất SSH tới MON01 và WEB01. Phần lab LAN đó là một sự cố khác, xảy ra sau. Em chưa xem được console máy ảo, nên chưa tách được VM tắt, NIC, hay đường public phía Azure.

### MTTD, MTTR, Manual và Auto

Script `export_remediation_metrics.py` đọc `instance/portal.db` và `instance/notify.log`. Xuất lại tối 20/12:

| Chỉ số | Giá trị |
| --- | --- |
| Job trong database | 145 |
| Job lab | 137 |
| Job lab đã có giờ bắt đầu | 135 |
| Verification passed và final SUCCESS | 54 |
| Tỷ lệ thành công trên job đã chạy | 40.00% |
| Job auto | 85 |
| Tỷ lệ auto trên job lab | 62.04% |
| MTTD trong vòng 1 giờ | 5 mẫu, trung bình 2.0 giây |
| MTTR trong vòng 1 giờ | 0 mẫu |
| Dòng notify.log | 527 |
| Notify accepted | 525 |
| Notify failed | 2 |

Alert 8 `NginxDown` của WEB01 vẫn giữ `starts_at` 28/10. Các incident tối nay dùng lại alert đó, nên MTTD và MTTR tính từ `starts_at` ra hàng chục ngày. Script không đưa các mẫu đó vào nhóm trong vòng một giờ. Em không lấy 2.0 giây làm MTTD của buổi 20/12.

Số dùng được của buổi tối là thời gian từ lúc incident mở đến lúc resolved, và thời gian job:

| Incident | Cách chạy | Job | Mở đến resolved | Job chạy | Chờ trước khi job bắt đầu | Verification |
| --- | --- | --- | --- | --- | --- | --- |
| INC-119 | AUTO | 140 | 10 giây | 4 giây | 3 giây | Nginx HTTP 200, 234 ms |
| INC-120 | AUTO | 141 | 10 giây | 3 giây | 3 giây | Nginx HTTP 200, 250 ms |
| INC-121 | AUTO | 142 | 9 giây | 3 giây | 3 giây | Nginx HTTP 200, 311 ms |
| INC-122 | MANUAL operator | 143 | 120 giây | 4 giây | 114 giây | Nginx HTTP 200, 266 ms |
| INC-123 | MANUAL operator | 144 | 60 giây | 4 giây | 54 giây | Nginx HTTP 200, 233 ms |
| INC-124 | AUTO | 145 | 9 giây | 3 giây | 3 giây | Nginx HTTP 200, 250 ms |

Job chạy khoảng 3 đến 4 giây ở cả hai cách. Phần Manual dài hơn vì incident chờ người bấm Run remediation: 114 giây với INC-122 và 54 giây với INC-123. Bốn lần Auto resolved trong 9 đến 10 giây.

Để đo Manual, auto remediation của Nginx WEB01 được giữ lại. Ảnh 20:40 và 20:44 ghi `Auto-remediation skipped: hold`, incident stays open, playbook was not started. Operator `bui.phuong@cucbong.id.vn` chạy job 143 và 144. Sau đó auto được trả lại. Job 145 lúc 20:51 là AUTO, SYSTEM, SUCCESS. Mã hiện tại không còn câu hold. Incident, job và audit của buổi đo không bị xóa.

Ảnh job 143 và job 144 vẫn hiện alert `NginxDown #8` là firing. Database sau đó ghi INC-122 và INC-123 resolved. Em ghi cả hai, không sửa ảnh.

### M05 và cửa sổ 24 giờ

Audit từ 18/12 đến 20/12 chỉ có các dòng trong giờ 20:00–20:59 ngày 20/12, 121 dòng. Không có chuỗi kiểm tra liên tục 24 giờ. Mẫu `/healthz` lúc 21:00 trả database ok. Mẫu đó không phải cửa sổ 24 giờ. Em không xác nhận M05.

### Chất lượng mã và kiểm thử

Tối 20/12, `bandit -r app -ll` exit code 0, không in issue. `pip-audit -r requirements.txt` trả về No known vulnerabilities found.

Bảy cảnh báo Medium B104 của tuần 12 đã được bỏ bằng `is_unspecified_address`. Địa chỉ AZURE01 trống không còn là chuỗi `0.0.0.0`. Bandit mức Low còn các lời gọi SSH trong `app/executors/ansible.py`. Pipeline dùng `-ll` nên các dòng Low không chặn.

Suite tối 20/12: 145 passed, 0 failed, 283.47 giây. Ba test mới so với 142 test tuần 12: Prometheus down nhưng host còn trả lời thì Healthy và exporter `UNKNOWN`; probe trực tiếp fail thì Unreachable; địa chỉ unspecified thì AZURE01 chưa được cấu hình. Độ phủ câu lệnh lần đo 20/12 sáng là 3945/5004, 79%.

Khi Prometheus down, host còn probe được không bị ghi Down. Chip `unknown` được thêm vào CSS để trạng thái `UNKNOWN` đọc được.

### Pipeline

Workflow nằm ở `.github/workflows/application.yml`. Job kiểm tra chạy Bandit, pip-audit, secret scan và pytest. Job deploy chỉ chạy sau khi job đó đạt.

Các lần chạy đã có link nằm trên repo cá nhân, nhánh `main`:

- https://github.com/NTGiaBao31/cloud-infrastructure-operations-portal/actions/runs/50525214893
- https://github.com/NTGiaBao31/cloud-infrastructure-operations-portal/actions/runs/50526269110
- https://github.com/NTGiaBao31/cloud-infrastructure-operations-portal/actions/runs/50526719950

Cả ba lần Success, gồm build image, deploy và health check `/healthz` trên runner. Địa chỉ đó là `http://127.0.0.1:5000` của runner, không phải portal lab. Repo nhóm dùng thư mục `application/`, nên workflow đưa lên repo nhóm trỏ vào thư mục đó.

Sau khi push nhánh `application`, repo nhóm chạy workflow: https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/actions/runs/50636409008. Commit `9ce09e4`. Job Required checks Success, gồm Bandit, pip-audit, secret scan và pytest. Job Build, deploy, and health check bị skipped vì nhánh không phải `main`. Ba lần deploy Success ở trên vẫn là các lần chạy trên repo cá nhân.

### UAT

Kịch bản Viewer, Operator, Admin đã viết. Chưa có người tham gia. Bảng thời gian, tỷ lệ thành công và điểm hài lòng để trống. Em không điền số giả và không sửa giao diện khi chưa có phản hồi.

## GitHub

| Kết quả | Commit message | Link | Commit |
| --- | --- | --- | --- |
| Code tuần 13 | Keep an answering host healthy when the monitoring backend is down. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2/application | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2 |
| Phân loại Docker | Keep an answering host healthy when the monitoring backend is down. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2/application/app/services/remediation.py | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2 |
| Backend down | Keep an answering host healthy when the monitoring backend is down. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2/application/app/services/metrics.py | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2 |
| Địa chỉ chưa cấu hình | Keep an answering host healthy when the monitoring backend is down. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2/application/app/validation.py | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2 |
| Test backend down | Keep an answering host healthy when the monitoring backend is down. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2/application/tests/test_prometheus.py | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2 |
| Pipeline | Keep an answering host healthy when the monitoring backend is down. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2/.github/workflows/application.yml | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2 |
| Code tuần 12 | Match the controller playbooks and keep jobs consistent when the portal restarts. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/435678f350e006d2a818a22918d8e66376b18d67 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/435678f350e006d2a818a22918d8e66376b18d67 |
| Báo cáo tuần 12 | Link the week 12 screenshots and report to their commit. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/c73121779b1df81ec95ec1a1b5e7c5e4ef88dbba/application/docs/week12 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/c73121779b1df81ec95ec1a1b5e7c5e4ef88dbba |
| Thư mục tuần 13 | Add the week 13 metrics report and the manual recovery screenshots. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/92cca909a17e1d3692ab50311964727df12979b6/application/docs/week13 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/92cca909a17e1d3692ab50311964727df12979b6 |
| Báo cáo Word tuần 13 | Add the week 13 metrics report and the manual recovery screenshots. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/92cca909a17e1d3692ab50311964727df12979b6/application/docs/week13/week-13-application.docx | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/92cca909a17e1d3692ab50311964727df12979b6 |
| Job 143 HTTP 200 | Add the week 13 metrics report and the manual recovery screenshots. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/92cca909a17e1d3692ab50311964727df12979b6/application/docs/week13/screenshots/job143-http200.jpg | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/92cca909a17e1d3692ab50311964727df12979b6 |
| Job 144 HTTP 200 | Add the week 13 metrics report and the manual recovery screenshots. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/92cca909a17e1d3692ab50311964727df12979b6/application/docs/week13/screenshots/job144-http200.jpg | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/92cca909a17e1d3692ab50311964727df12979b6 |
| INC-122 resolved | Add the week 13 metrics report and the manual recovery screenshots. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/92cca909a17e1d3692ab50311964727df12979b6/application/docs/week13/screenshots/inc122-resolved.jpg | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/92cca909a17e1d3692ab50311964727df12979b6 |
| Auto đang hold | Add the week 13 metrics report and the manual recovery screenshots. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/92cca909a17e1d3692ab50311964727df12979b6/application/docs/week13/screenshots/web01-hold.jpg | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/92cca909a17e1d3692ab50311964727df12979b6 |
| CSV số liệu | Add the week 13 metrics report and the manual recovery screenshots. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/92cca909a17e1d3692ab50311964727df12979b6/application/docs/week13/metrics/remediation-summary.csv | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/92cca909a17e1d3692ab50311964727df12979b6 |
| Pipeline repo nhóm | Link the week 13 screenshots and report to their commit. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/actions/runs/50636409008 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/9ce09e40003a368526af39a9b376f714149ecbad |

## Luồng đã kiểm tra

- INC-111 vẫn OPEN. Job 132 fail ở bước Verify app01-web container is running sau khi Docker đã restart.
- Hai test phân loại container và Docker: 2 passed tối 20/12. Job 137 ngày 16/12 là lần chạy thật `restart_container` sau khi đổi logic.
- AZURE01 lúc 21:00 không trả lời ping, cổng 22 và cổng 80. SSH MON01 cũng timeout. NSG không bị đổi.
- Manual WEB01: job 143 và 144 SUCCESS. Auto sau khi trả lại: job 145 SUCCESS.
- Tỷ lệ thành công lab 40.00%. Tỷ lệ auto 62.04%. MTTR trong vòng một giờ theo `starts_at` của alert cũ: 0 mẫu.
- Không có dữ liệu 24 giờ. M05 chưa được xác nhận.
- Bandit `-ll` sạch. pip-audit: No known vulnerabilities found.
- Suite: 145 passed, 0 failed, 283.47 giây.
- UAT chưa có người tham gia.
- Zip tối nay có 12 ảnh. Không có ảnh INC-111, không có ảnh SSH AZURE01, không có ảnh SHA-256.

## Ảnh test case

![20/12 20:15. WEB01 All checks OK. Auto-remediation started restart_nginx. Job 140 queued, gắn NginxDown.](screenshots/web01-auto-queued.jpg)

![20/12 20:14. Drawer ghi service is up nên auto không chạy. Cùng khung, check vẫn ghi WEB01 Nginx :80 is down.](screenshots/web01-skip-service-up.jpg)

![20/12 20:41. INC-122 OPEN. Restart Nginx, LOW, approval Not required. Chưa có job.](screenshots/inc122-open.jpg)

![20/12 20:41. Dashboard. WEB01 Nginx :80 down. Auto-remediation skipped: hold. AZURE01 nginx_down còn critical.](screenshots/dashboard-hold.jpg)

![20/12 20:42. Job 143 WEB01 restart_nginx MANUAL, operator, incident 122. Alert trên ảnh vẫn firing.](screenshots/job143-header.jpg)

![20/12 20:42. Job 143 verification PASSED. Nginx HTTP 200, 266 ms.](screenshots/job143-http200.jpg)

![20/12 20:42. INC-122 resolved trên timeline. Related job 143. Operator bui.phuong.](screenshots/inc122-resolved.jpg)

![20/12 20:44. INC-123 OPEN. Restart Nginx, LOW. Chưa có job.](screenshots/inc123-open.jpg)

![20/12 20:44. WEB01 Nginx :80 down. Auto-remediation skipped: hold. SSH UP.](screenshots/web01-hold.jpg)

![20/12 20:45. Job 144 WEB01 restart_nginx MANUAL, incident 123. Alert trên ảnh vẫn firing.](screenshots/job144-header.jpg)

![20/12 20:44. Job 144 verification PASSED. Nginx HTTP 200, 233 ms.](screenshots/job144-http200.jpg)

![20/12 20:45. INC-123 RESOLVED. Related job 144. Timeline Recovery confirmed.](screenshots/inc123-resolved.jpg)

## Khai báo sử dụng AI

Công cụ: Cursor (Grok), dùng khi viết code và khi đối database.

Mục đích: Nhờ tách container down khỏi Docker service down, xuất CSV MTTD và MTTR, và dựng workflow kiểm tra trước khi deploy.

Commit code tuần 13: https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2. Commit tuần 12: https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/435678f350e006d2a818a22918d8e66376b18d67.

AI gợi ý không lấy `starts_at` của alert cũ làm MTTD của buổi đo tối 20/12, và không kết luận M05 khi audit không có đủ 24 giờ.

Phần em tự làm: Em đối job 132 đến 145, chạy lại hai test phân loại, đo ping và cổng AZURE01 từ laptop, chụp và đối 12 ảnh, chạy Bandit, pip-audit và suite. INC-111 vẫn OPEN. Em chịu trách nhiệm về mã nguồn, số liệu lab và nội dung báo cáo này.

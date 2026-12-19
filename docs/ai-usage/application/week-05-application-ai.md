# Nhật ký AI Application – Tuần 5

- Sinh viên: Nguyễn Thế Gia Bảo
- Công cụ: Cursor (Grok)
- Thời gian sử dụng: 28/10/2026 – 02/11/2026
- Số prompt: 27

## Phạm vi sử dụng

Hoàn thiện Management Pre-check, Post-execution Verification, Job Detail, Alert–Job Correlation, Retry và Audit Log. Phân tích lỗi khi kênh quản trị SSH hoặc WinRM không khả dụng và hỗ trợ chỉnh sửa tài liệu tuần 5.

## Prompt đã sử dụng

### Prompt 01 — 28/10/2026 18:58

```text
Giờ làm tiếp các chức năng mới:
- Từ alert, gợi ý đúng remediation action theo server/service.
- Trước khi tạo job, gọi pre-check để biết target còn quản lý được không.
- Nếu management channel down:
  - không cho Execute
  - ghi rõ lý do blocked
- Thêm bước verification sau khi Ansible chạy:
  - không chỉ nhìn exit code
  - phải xác nhận service thực sự lên lại
- Bổ sung Job Detail:
  - server
  - action
  - trigger
  - start/end
  - duration
  - exit code
  - output
  - verification result
- Liên kết Alert ↔ Job:
  - Alert nào đã tạo remediation job nào
  - Job biết được trigger từ alert nào
- Bổ sung Retry cho job failed.
- Mở rộng Audit:
  - remediation.blocked
  - remediation.verified
  - remediation.failed
- Chụp evidence cho:
  - suggested remediation
  - blocked remediation
  - verification success
  - failed + retry
  - Alert ↔ Job
Flow App Week 5:
Alert
→ Suggested Action
→ Pre-check
→ Execute
→ Ansible
→ Verification
→ Success / Failed / Blocked
→ Audit

Job phải phản ánh đúng failure
- Success
- Failed
- Blocked / Unreachable
- Verification Failed

Lưu đầy đủ execution result
- exit code
- stdout
- stderr/error
- start/end time
- duration
- verification result

Pre-check trước khi tạo/chạy job
- nếu target không quản lý được thì không chạy playbook
- hiện lý do rõ ràng
- ghi audit

Verification sau execution
- không được báo Success chỉ vì Ansible return 0
- phải đợi kết quả post-check từ Infra

Job Detail
- server
- action
- trigger
- execution output
- verification result
- audit events

Retry cho failed job
- nếu kịp thì thêm Retry
- tạo job mới, không sửa job cũ

Sau khi failure handling ổn mới làm tiếp
- Alert → suggested remediation
- Alert ↔ Job
- audit mở rộng
Thực hiện build cho toi đi
```

### Prompt 02 — 28/10/2026 21:18

```text
Tắt hết đi
```

### Prompt 03 — 29/10/2026 20:51

```text
Mở portal đi
```

### Prompt 04 — 29/10/2026 21:26

```text
Bổ sung kiểm tra management channel trước khi chạy remediation.

Yêu cầu:

Thêm probe SSH port 22 cho WEB01 192.168.10.11.

Thêm probe SSH port 22 cho APP01 192.168.10.12.

WIN01 tiếp tục dùng WinRM port 5985 làm management check.

Hiển thị trạng thái management channel trên Portal, ví dụ:

SSH UP

SSH DOWN

WinRM UP

WinRM DOWN

Trước khi chạy remediation phải kiểm tra management channel.

Nếu SSH/WinRM DOWN:

Không chạy Ansible playbook.

Không tạo remediation job bình thường.

Hiển thị thông báo: Remediation unavailable - management channel is unreachable.

Ghi audit event kiểu remediation.blocked kèm lý do.

Không được đánh dấu cả server là Unreachable chỉ vì SSH port 22 down.

Trạng thái host vẫn dựa vào exporter/service hiện tại, còn management channel phải hiển thị riêng.

Test case hiện tại:

WEB01
Node Exporter :9100 = UP
Nginx :80 = UP
SSH :22 = DOWN

Kết quả mong đợi:

WEB01 vẫn còn hoạt động
SSH :22 = DOWN
Remediation = unavailable
Không chạy restart_nginx
Audit = remediation.blocked
Thực hiện cho tôi đi
Build
```

### Prompt 05 — 29/10/2026 21:38

```text
WEB01 vẫn hoạt động bình thường, Nginx vẫn chạy, Node Exporter vẫn UP, nhưng SSH port 22 bị DOWN.
Ý nghĩa:
Server chưa chết, service chưa chết, nhưng Ansible mất đường điều khiển vì MON01 quản lý WEB01 qua SSH. Nếu Portal vẫn cố chạy restart_nginx thì job chỉ fail vô ích.
công việc cần làm chỉ là Management channel DOWN
→ không chạy remediation
→ block action
→ báo lý do rõ ràng
→ ghi audit
```

### Prompt 06 — 29/10/2026 22:15

```text
APP01 vẫn đang Healthy.
Node Exporter :9100 vẫn UP.
App :8080 vẫn UP.
Nhưng SSH :22 của APP01 đang down.
Portal vẫn chạy restart_container.
Ansible cố SSH tới 192.168.10.12:22 rồi fail:
No route to host
Recap:
unreachable=1
failed=0
APP01 vẫn sống
App vẫn chạy
nhưng SSH chết

Portal vẫn cố gọi Ansible
→ Ansible không vào được APP01
→ Job UNREACHABLE
“không pre-check thì sẽ tạo job vô ích và Ansible fail ở tầng connection”., cái này là lỗi nên phải giữ lại  viết vào báo cáo, sau đó sửa lại lỗi

Cần sửa logic giống WEB01:
Thêm/đảm bảo probe SSH 192.168.10.12:22.
Trước khi chạy restart_container, kiểm tra SSH management channel.
Nếu SSH DOWN:
Không gọi ansible-playbook.
Không tạo execution job bình thường.
Hiển thị thông báo Remediation unavailable - APP01 SSH management channel is unreachable.
Ghi audit remediation.blocked.
Reason nên ghi rõ APP01 management channel SSH :22 is down.
APP01 vẫn có thể là Healthy nếu Node Exporter :9100 và App :8080 vẫn UP; SSH down phải hiển thị riêng, không đánh đồng với host down.
Khi SSH UP lại thì restart_container hoạt động bình thường

Thực hiện cho tôi đi
Build
```

### Prompt 07 — 29/10/2026 22:26

```text
Làm lại cho tôi Check SSH port 22 của APP01 trước khi chạy restart_container.

Nếu SSH DOWN:

không gọi playbook

không tạo execution job mới

ghi remediation.blocked

reason: APP01 management channel SSH :22 is down

hiển thị Remediation unavailable

APP01 vẫn có thể Healthy nếu :9100 và :8080 UP; SSH down chỉ là management-channel failure.
```

### Prompt 08 — 29/10/2026 22:37

```text
Vẫn chưa được lại ra như này fix cho tôi đi
```

### Prompt 09 — 29/10/2026 22:49

```text
Tắt đi
```

### Prompt 10 — 30/10/2026 19:10

```text
https://github.com/Graphify-Labs/graphify.git
Tôi muốn cài cái này, cài cho tôi đi
```

### Prompt 11 — 30/10/2026 19:16

```text
/graphify
```

### Prompt 12 — 30/10/2026 19:46

```text
/graphify.
```

### Prompt 13 — 30/10/2026 19:53

```text
Tôi muốn coi cái biểu đồ thì sao
```

### Prompt 14 — 30/10/2026 19:56

```text
Được ròi tắt đi
```

### Prompt 15 — 30/10/2026 19:59

```text
Tôi muốn hiện thêm thông tin như cái web01, trong bảng có cái giờ này" · 2026-10-23T14:20:43.997072+00:00" sửa lại cho tôi luôn

Làm thêm cái Job detail
Job Detail có verification result rõ hơn
Alert ↔ Job correlation
Retry failed job
Alert cũng phải có thông báo

Thực hiện cho tôi đi
Build
```

### Prompt 16 — 30/10/2026 20:14

```text
Tôi muốn khong hiện cái UTC + 7 được khong
```

### Prompt 17 — 30/10/2026 20:37

```text
Tắt đi
```

### Prompt 18 — 30/10/2026 20:41

```text
Mở lại đi
```

### Prompt 19 — 30/10/2026 20:49

```text
làm lại cho toi
hiện thì đúng nhưng log bị sai
audit log chỉ lúc down
còn lúc về chưa thấy
phải để nó liên tục chứ
Sao chỉ có 1 log z
tắt bật hay làm gì cũng phải có log với thời gian
Build lại đi
```

### Prompt 20 — 30/10/2026 20:56

```text
Down up đúng ròi. Rồi remediation và log đâu, tôi cần chi tiết mà
Làm lại đi
```

### Prompt 21 — 30/10/2026 21:20

```text
@c:\Users\Gia Bao\Downloads\week-04-application.docx Đọc và làm theo form chi tiết như này đầy đủ các link git commit các kiểu đủ loại các ảnh test case cho tuần 5 cho tôi với các nội dung và điều cần lưu ý sau đây:
- Từ alert, gợi ý đúng remediation action theo server/service.
- Trước khi tạo job, gọi pre-check để biết target còn quản lý được không.
- Nếu management channel down:
  - không cho Execute
  - ghi rõ lý do blocked
- Thêm bước verification sau khi Ansible chạy:
  - không chỉ nhìn exit code
  - phải xác nhận service thực sự lên lại
- Bổ sung Job Detail:
  - server
  - action
  - trigger
  - start/end
  - duration
  - exit code
  - output
  - verification result
- Liên kết Alert ↔ Job:
  - Alert nào đã tạo remediation job nào
  - Job biết được trigger từ alert nào
- Bổ sung Retry cho job failed.
- Mở rộng Audit:
  - remediation.blocked
  - remediation.verified
  - remediation.failed
- Chụp evidence cho:
  - suggested remediation
  - blocked remediation
  - verification success
  - failed + retry
  - Alert ↔ Job
Flow App Week 5:
Alert
→ Suggested Action
→ Pre-check
→ Execute
→ Ansible
→ Verification
→ Success / Failed / Blocked
→ Audit

Job phải phản ánh đúng failure
- Success
- Failed
- Blocked / Unreachable
- Verification Failed

Lưu đầy đủ execution result
- exit code
- stdout
- stderr/error
- start/end time
- duration
- verification result

Pre-check trước khi tạo/chạy job
- nếu target không quản lý được thì không chạy playbook
- hiện lý do rõ ràng
- ghi audit

Verification sau execution
- không được báo Success chỉ vì Ansible return 0
- phải đợi kết quả post-check từ Infra

Job Detail
- server
- action
- trigger
- execution output
- verification result
- audit events

Retry cho failed job
- nếu kịp thì thêm Retry
- tạo job mới, không sửa job cũ

Sau khi failure handling ổn mới làm tiếp
- Alert → suggested remediation
- Alert ↔ Job
- audit mở rộng

Bổ sung kiểm tra management channel trước khi chạy remediation.

Yêu cầu:

Thêm probe SSH port 22 cho WEB01 192.168.10.11.

Thêm probe SSH port 22 cho APP01 192.168.10.12.

WIN01 tiếp tục dùng WinRM port 5985 làm management check.

Hiển thị trạng thái management channel trên Portal, ví dụ:

SSH UP

SSH DOWN

WinRM UP

WinRM DOWN

Trước khi chạy remediation phải kiểm tra management channel.

Nếu SSH/WinRM DOWN:

Không chạy Ansible playbook.

Không tạo remediation job bình thường.

Hiển thị thông báo: Remediation unavailable - management channel is unreachable.

Ghi audit event kiểu remediation.blocked kèm lý do.

Không được đánh dấu cả server là Unreachable chỉ vì SSH port 22 down.

Trạng thái host vẫn dựa vào exporter/service hiện tại, còn management channel phải hiển thị riêng.

Test case hiện tại:

WEB01
Node Exporter :9100 = UP
Nginx :80 = UP
SSH :22 = DOWN

Kết quả mong đợi:

WEB01 vẫn còn hoạt động
SSH :22 = DOWN
Remediation = unavailable
Không chạy restart_nginx
Audit = remediation.blocked

WEB01 vẫn hoạt động bình thường, Nginx vẫn chạy, Node Exporter vẫn UP, nhưng SSH port 22 bị DOWN.
Ý nghĩa:
Server chưa chết, service chưa chết, nhưng Ansible mất đường điều khiển vì MON01 quản lý WEB01 qua SSH. Nếu Portal vẫn cố chạy restart_nginx thì job chỉ fail vô ích.
công việc cần làm chỉ là Management channel DOWN
→ không chạy remediation
→ block action
→ báo lý do rõ ràng
→ ghi audit

WEB01 vẫn Healthy
Node Exporter :9100 vẫn UP
Nginx :80 vẫn UP
nhưng SSH :22 đã DOWN
Portal ghi remediation.blocked
lý do: WEB01 management channel SSH :22 is down
và quan trọng nhất: playbook không được chạy

Server vẫn hoạt động bình thường, website vẫn chạy, nhưng Ansible không còn đường SSH để điều khiển WEB01. Vì vậy hệ thống không cố restart Nginx một cách vô ích, mà chủ động chặn remediation và ghi rõ lý do.

APP01 vẫn đang Healthy.
Node Exporter :9100 vẫn UP.
App :8080 vẫn UP.
Nhưng SSH :22 của APP01 đang down.
Portal vẫn chạy restart_container.
Ansible cố SSH tới 192.168.10.12:22 rồi fail:
No route to host
Recap:
unreachable=1
failed=0
APP01 vẫn sống
App vẫn chạy
nhưng SSH chết

Portal vẫn cố gọi Ansible
→ Ansible không vào được APP01
→ Job UNREACHABLE
“không pre-check thì sẽ tạo job vô ích và Ansible fail ở tầng connection”., cái này là lỗi nên phải giữ lại  viết vào báo cáo, sau đó sửa lại lỗi

Cần sửa logic giống WEB01:
Thêm/đảm bảo probe SSH 192.168.10.12:22.
Trước khi chạy restart_container, kiểm tra SSH management channel.
Nếu SSH DOWN:
Không gọi ansible-playbook.
Không tạo execution job bình thường.
Hiển thị thông báo Remediation unavailable - APP01 SSH management channel is unreachable.
Ghi audit remediation.blocked.
Reason nên ghi rõ APP01 management channel SSH :22 is down.
APP01 vẫn có thể là Healthy nếu Node Exporter :9100 và App :8080 vẫn UP; SSH down phải hiển thị riêng, không đánh đồng với host down.
Khi SSH UP lại thì restart_container hoạt động bình thường

Check SSH port 22 của APP01 trước khi chạy restart_container.

Nếu SSH DOWN:

không gọi playbook

không tạo execution job mới

ghi remediation.blocked

reason: APP01 management channel SSH :22 is down

hiển thị Remediation unavailable

APP01 vẫn có thể Healthy nếu :9100 và :8080 UP; SSH down chỉ là management-channel failure.

APP01 vẫn Healthy
Node Exporter :9100 = UP
App :8080 = UP
nhưng Portal đã phát hiện riêng:- SSH :22 is down
- Remediation unavailable

quan trọng nhất: Portal đã block remediation trước khi gọi Ansible
tức là không còn kiểu:- tạo job
- gọi playbook
- rồi mới UNREACHABLE
Khi SSH trên APP01 bị dừng nhưng Node Exporter và ứng dụng vẫn hoạt động, Portal vẫn xác định APP01 đang Healthy nhưng management channel không khả dụng. Hệ thống chặn restart_container trước khi gọi Ansible và hiển thị Remediation unavailable - APP01 management channel SSH :22 is down. Điều này giúp tránh tạo job thất bại không cần thiết khi target vẫn sống nhưng không thể quản trị từ MON01.

Khi WinRM trên WIN01 bị dừng nhưng Windows Exporter vẫn hoạt động, Portal xác định WIN01 ở trạng thái Degraded thay vì Unreachable. Hệ thống phát hiện management channel WinRM :5985 không khả dụng, chặn remediation trước khi gọi Ansible và hiển thị Remediation unavailable. Điều này tránh tạo job thất bại không cần thiết khi target vẫn sống nhưng không thể được quản trị từ MON01.

là ssh lên thì có thể restart được
còn ko thì sẽ ko restart được

Từ những nội dung này và trong nội dung tôi đưa bạn làm
Thực hiện cho tôi
```

### Prompt 22 — 30/10/2026 21:42

```text
c:\Users\Gia Bao\Downloads\week-05-application.docx Viết lại văn kể của tôi ngôn ngữ tự nhiên học thuật về các việc đã làm để còn đẩy lên github nữa với tên là week05 vào file dóc như cấu trúc tôi có gửi cho bạn từ trước. Toi đã cung cấp cho bạn các ảnh toi đã chụp để bỏ vào báo cáo đó
```

### Prompt 23 — 30/10/2026 21:52

```text
@c:\Users\Gia Bao\Downloads\week-05-application.docx Cho tôi đầy đủ link commit các kiểu ròi đẩy mọi thứ lên github như cấu trúc tôi đã gửi từ trước đó nhớ khong
```

### Prompt 24 — 30/10/2026 22:04

```text
khi sắp báo cáo này theo form tuần 4, từ
Bỏ câu này cho toi sửa lại trên github đi
```

### Prompt 25 — 30/10/2026 22:11

```text
Rồi tắt đi
```

### Prompt 26 — 30/10/2026 22:12

```text
Từ lúc toi add con graphify này thì nãy giờ có xài hao token nữa khong
```

### Prompt 27 — 02/11/2026 20:52

```text
Bây giờ tôi chạy cho làm dự án thì có càn phải chạy graphifi gì trướ khong z
```

## Nội dung AI hỗ trợ

- Hỗ trợ xây dựng Management Pre-check trước khi thực thi remediation.
- Phân tích sự khác biệt giữa Host Status, Service Health và Management Channel.
- Hỗ trợ xử lý lỗi APP01 khi Ansible không thể kết nối SSH.
- Đề xuất cơ chế chặn remediation khi SSH hoặc WinRM không khả dụng.
- Hỗ trợ xây dựng Post-execution Verification.
- Hỗ trợ hoàn thiện Job Detail, Retry và liên kết Alert với Job.
- Hỗ trợ mở rộng Audit Log và ghi nhận thời gian thay đổi trạng thái.
- Tham khảo cách cài đặt và sử dụng Graphify.
- Hỗ trợ chỉnh sửa báo cáo và quản lý tài liệu trên GitHub.

## Phần sinh viên tự thực hiện

- Phối hợp với Infrastructure tạo các tình huống lỗi trên môi trường lab.
- Kiểm tra tình trạng dịch vụ và kênh quản trị của WEB01, APP01 và WIN01.
- Đối chiếu lỗi APP01 phát sinh ngày 23/10 và kết quả kiểm tra ngày 30/10.
- Giữ lại các job thất bại để làm minh chứng cho quá trình phát hiện và sửa lỗi.
- Kiểm tra kết quả remediation, Audit Log và trạng thái trên Portal.
- Thu thập hình ảnh, rà soát mã nguồn và cập nhật tài liệu trên GitHub.

## Xác nhận sử dụng AI

Sinh viên xác nhận các prompt trên là những yêu cầu đã gửi cho Cursor trong tuần 5. Kết quả do AI đề xuất được kiểm tra và điều chỉnh thông qua quá trình thử nghiệm thực tế.

Sinh viên chịu trách nhiệm về mã nguồn, kết quả kiểm thử và nội dung báo cáo. AI không thay thế quá trình kiểm thử và nghiệm thu sản phẩm.

Nhật ký được tổng hợp từ tài liệu gốc, không bao gồm toàn bộ phản hồi của AI.

## Tài liệu liên quan

https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/main/application/docs/week05

**Ngày lập nhật ký:** 17/12/2026

**Người lập:** Nguyễn Thế Gia Bảo

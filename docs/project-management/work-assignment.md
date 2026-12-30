# BẢNG PHÂN CÔNG CÔNG VIỆC

## 1. Thông tin đề tài

**Đề tài:** Xây dựng hệ thống giám sát và tự động hóa vận hành hạ tầng trong môi trường Hybrid Cloud.

## 2. Phân công theo vai trò

| Thành viên | Vai trò | Công việc phụ trách |
|---|---|---|
| Đỗ Đặng Thái Bảo | Infrastructure / System / Cloud | Thiết kế và triển khai hạ tầng, Linux, Windows Server, Networking, Monitoring, Ansible, Microsoft Azure, Entra ID và kiểm thử Infrastructure. |
| Nguyễn Thế Gia Bảo | Application / Integration | Phát triển Operations Portal, Database, API Integration, Automation Workflow, SSO, RBAC, Approval, Incident Management, Audit Log và Notification. |

Hai thành viên cùng thống nhất kiến trúc, tích hợp hệ thống, kiểm thử các tình huống sự cố và xây dựng tài liệu đề tài.

## 3. Bảng phân công theo từng tuần

| Tuần | Nội dung | Đỗ Đặng Thái Bảo | Nguyễn Thế Gia Bảo | Trạng thái | Chi tiết |
|---|---|---|---|---|---|
| 01 | System Design | Thiết kế kiến trúc hạ tầng, VM, Network, IP và Port Plan. | Thiết kế Application Architecture, Database, Wireframe và các module Portal. | Hoàn thành | [Tuần 01](weekly-progress/week01.md) |
| 02 | System Deployment | Triển khai các VM, dịch vụ, SSH, WinRM và Monitoring Exporter. | Phát triển Portal, Database, Login, RBAC và các module cơ bản. | Hoàn thành | [Tuần 02](weekly-progress/week02.md) |
| 03 | Monitoring & Alerting | Triển khai Prometheus, Grafana, Alertmanager và Remote Access. | Tích hợp Prometheus API, Dashboard và Alertmanager Webhook. | Hoàn thành | [Tuần 03](weekly-progress/week03.md) |
| 04 | Ansible Automation | Triển khai Ansible Control Node, Inventory và Remediation Playbook. | Tích hợp Portal với Ansible và Automation Jobs. | Hoàn thành nội dung chính | [Tuần 04](weekly-progress/week04.md) |
| 05 | Failure Handling | Kiểm thử Execution Failed, Management Channel Down và Verification Failed. | Xây dựng Pre-check, Verification, Retry, Job Detail và Audit Log. | Hoàn thành | [Tuần 05](weekly-progress/week05.md) |
| 06 | Controlled Auto-remediation | Xác định action an toàn và phối hợp kiểm thử Auto-remediation. | Xây dựng Cooldown, Retry Policy, Duplicate Handling và Auto-remediation. | Hoàn thành nội dung chính | [Tuần 06](weekly-progress/week06.md) |
| 07 | Hybrid Cloud Integration | Triển khai Azure VM, Entra ID, Graph Permission và Distribution Group. | Tích hợp Azure Monitoring, SSO, RBAC và Email Notification. | Hoàn thành | [Tuần 07](weekly-progress/week07.md) |
| 08 | Runbook & Manual Remediation | Xây dựng Runbook, Action Matrix, Ansible Vault và kiểm thử Manual Remediation. | Kiểm thử RBAC, Audit Trail, Duplicate Handling và Notification. | Hoàn thành nội dung chính | [Tuần 08](weekly-progress/week08.md) |
| 09 | Approval & Risk Control | Xây dựng Risk Matrix, Approval Policy, MEDIUM/HIGH Playbook và kiểm thử. | Phát triển Approval Workflow, Approval Queue, RBAC, Audit và Notification. | Hoàn thành nội dung chính | [Tuần 09](weekly-progress/week09.md) |
| 10 | Incident Management Workflow | Kiểm thử Incident Lifecycle, Service Recovery, Failure Handling và Recurring Incident. | Phát triển Incident Management, liên kết Alert/Job, Lifecycle, giao diện và Audit. | Đang thực hiện | Cập nhật sau |
| 11 | Theo roadmap | Cập nhật phân công theo kế hoạch. | Cập nhật phân công theo kế hoạch. | Kế hoạch | — |
| 12 | Theo roadmap | Cập nhật phân công theo kế hoạch. | Cập nhật phân công theo kế hoạch. | Kế hoạch | — |
| 13 | Performance & Metrics Evaluation | Đánh giá tài nguyên, Monitoring Availability, Azure Connectivity và so sánh Auto/Manual Recovery. | Đánh giá hiệu năng Application, kiểm thử tự động, Coverage, Security và CI/CD. | Hoàn thành | Báo cáo tuần 13 đã được GVHD duyệt. |
| 14 | Infrastructure Verification & Defense Preparation | Phân tích kết nối Azure, đánh giá Monitoring 4 giờ, rà soát tài liệu và chuẩn bị demo. | Rà soát UAT, phân tích M06, chuẩn bị kịch bản demo và slide Application. | Đang thực hiện | Bổ sung theo nhận xét GVHD và GVPB. |
| 15 | UAT bổ sung và chuẩn bị bảo vệ | Bật lab, phối hợp diễn tập demo. | Rà soát tác vụ UAT còn thiếu, ghi hạn chế nếu chưa tổ chức được phiên mới, chuẩn bị demo và giải trình M06, MTTD, MTTR, UAT. Slide Application làm riêng. | Đang thực hiện | Lab ngày 30/12 chưa bật. UAT bổ sung chưa tổ chức. |

## 4. Công việc chung

| Công việc | Thành viên thực hiện |
|---|---|
| Thống nhất kiến trúc và phạm vi hệ thống | Cả hai |
| Tích hợp Infrastructure và Application | Cả hai |
| Kiểm thử Monitoring và Remediation | Cả hai |
| Kiểm thử các tình huống sự cố thực tế | Cả hai |
| Rà soát kết quả và phản hồi của GVHD | Cả hai |
| Cập nhật GitHub và tài liệu | Cả hai |
| Chuẩn bị báo cáo và bảo vệ đề tài | Cả hai |

## 5. Theo dõi kết quả thực hiện

Kết quả công việc của từng thành viên được cập nhật trong thư mục [Weekly Progress](weekly-progress/).

Các nội dung chưa thực hiện được ghi nhận ở trạng thái kế hoạch hoặc đang thực hiện. Kết quả và minh chứng sẽ được bổ sung theo tiến độ thực tế của từng tuần.

## 6. Thống kê thời gian thực hiện

### Tuần 13

| Thành viên | Nội dung công việc | Số giờ |
|---|---|---:|
| Đỗ Đặng Thái Bảo | Đánh giá tài nguyên hệ thống, Monitoring Availability, kiểm tra kết nối AZURE01, kiểm thử Auto/Manual Recovery, tổng hợp kết quả và biên soạn tài liệu khóa luận. | 10 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Kiểm thử Application, Coverage và Security | 4 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Đánh giá CI/CD và tổng hợp Metrics | 4 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Thực nghiệm UAT, công tắc Auto-remediation, hoàn thiện tài liệu và báo cáo tuần | 6 giờ (ước tính) |

### Tuần 14

| Thành viên | Nội dung công việc | Số giờ |
|---|---|---:|
| Đỗ Đặng Thái Bảo | Hoàn thiện khóa luận, kiểm tra Azure VM, NIC, NSG, IP Flow Verify, phân tích TCP, đánh giá Monitoring Availability, rà soát tài liệu và chuẩn bị kịch bản demo. | 10 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Rà soát dữ liệu UAT và phân tích M06 | 5 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Chuẩn bị kịch bản demo Application. Slide Application để sau | 2 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Chốt báo cáo tuần 14, điền giờ làm việc, đối chiếu UAT trên bản PDF luận văn | 2 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Kiểm tra lại M05, Azure Portal, UAT, luận văn. Viết báo cáo form tuần 13 | 2 giờ (ước tính) |
| Cả hai | Hoàn thiện báo cáo khóa luận và chuẩn bị phản biện | — |

### Tuần 15

| Thành viên | Nội dung công việc | Số giờ |
|---|---|---:|
| Nguyễn Thế Gia Bảo | Kiểm tra lab và portal ngày 30/12 | 0,5 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Rà soát tác vụ UAT còn thiếu của Viewer, Operator, Admin | 1,5 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Lập kế hoạch UAT bổ sung và ghi hạn chế khi lab chưa bật | 1 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Giải trình M06, MTTD, MTTR, UAT và phối hợp diễn tập demo | 2 giờ (ước tính) |
| Nguyễn Thế Gia Bảo | Viết báo cáo tuần 15, bảng giờ và AI log | 1,5 giờ (ước tính) |
| Cả hai | Diễn tập demo khi lab được bật lại | — |

### Đối chiếu lịch sử cập nhật GitHub

| Ngày | Thời gian commit | Nội dung cập nhật |
|---|---|---|
| 20/12/2026 | 16:06–16:10 | Tài liệu đánh giá hiệu năng và hình ảnh tuần 13 |
| 28/12/2026 | 13:08 | Kết quả phân tích Azure và Monitoring Availability |
| 28/12/2026 | 14:25 | Kịch bản demo Infrastructure |
| 28/12/2026 | 22:15–22:16 | Hình ảnh kiểm tra và tài liệu mô tả |

### Ghi chú

Số giờ làm việc được ước tính dựa trên thời gian triển khai, kiểm thử, phân tích kết quả và biên soạn tài liệu trong từng tuần.

Các tài liệu được tổng hợp và cập nhật lên GitHub theo từng đợt nên thời điểm commit không phản ánh toàn bộ thời gian thực hiện công việc.

Thời gian hệ thống tự động thu thập Metrics không được tính toàn bộ vào thời gian làm việc trực tiếp của sinh viên.

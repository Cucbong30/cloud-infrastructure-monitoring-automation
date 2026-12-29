# Báo cáo Tuần 14

Nguyễn Thế Gia Bảo – Application / Integration

## Công việc được phân công

- Rà soát kết quả UAT với yêu cầu GVHD. Mời người dùng chạy ba kịch bản Viewer, Operator, Admin và ghi số liệu. Không điền số giả.
- Điền bảng giờ làm việc tuần 13 và tuần 14. Thầy lưu ý 6 commit tài liệu 16:06–16:10 tuần 13 đẩy gộp, chưa khai số giờ.
- Rà soát Application trước bảo vệ và soạn kịch bản demo.
- Trả lời câu hỏi GVPB về timeline UAT, dữ liệu khảo sát gốc, và M06.
- Rà soát nhật ký AI Application tuần 1–13, bổ sung tuần 14.
- Việc thầy giao sau tuần 13: giữ lab chạy liên tục và thu đủ 24 giờ cho M05 ≥ 99%; vào console Azure tách nguyên nhân AZURE01 theo VM, NIC, public IP, nếu không được quyền thì ghi rõ; chuẩn bị tuần cuối gồm báo cáo khóa luận, tài liệu tham khảo, kiểm tra trùng lặp, kịch bản demo.
- Viết báo cáo tuần 14 theo form tuần 13, đưa lên GitHub nhóm.

Slide Application để sau.

## Kết quả thực hiện

Giờ dưới đây là giờ máy, UTC+7. Lab và portal được kiểm tra lại chiều 29/12. Tuần này không đổi code Application.

### M05 và cửa sổ 24 giờ

Đây là hạng mục thầy ghi chưa đạt sau tuần 13.

Tuần 12 và tuần 13 đều chưa có chuỗi thu thập liên tục 24 giờ. Tài liệu Infrastructure tuần 12 ghi M05 Not Evaluated vì chưa đủ 24 giờ. Báo cáo tuần 13 của em ghi audit 18/12–20/12 chỉ có giờ 20:00–20:59 ngày 20/12.

Chiều 29/12, lúc 14:25 và 14:26, laptop vẫn ping được 8.8.8.8. Cùng lúc đó AZURE01 ping timeout, cổng 22 và cổng 80 DOWN, MON01 và WEB01 cổng 22 DOWN, portal cổng 5000 DOWN. Trình duyệt mở `http://127.0.0.1:5000/healthz` báo Connection Failed, `ERR_CONNECTION_REFUSED`.

Lab không chạy. Portal không chạy. Em không bắt đầu được cửa sổ 24 giờ trong buổi này. Em không lấy mẫu ngắn hay `/healthz` cũ để kết luận ≥ 99%. M05 vẫn chưa xác nhận. Đây vẫn là hạng mục chưa đạt.

Chi tiết lần đo: [lab-check-2026-12-29.md](lab-check-2026-12-29.md).

### AZURE01 trên console Azure

Thầy yêu cầu vào console Azure tách VM, NIC và public IP. Nếu không được quyền thì ghi rõ.

Tối 20/12 AZURE01 `20.243.24.91` không trả lời ping, cổng 22, cổng 80 và cổng 9100. Em không mở Azure Portal lúc đó. NSG không bị đổi.

Chiều 29/12 AZURE01 vẫn ping timeout, cổng 22 và cổng 80 DOWN. Lệnh `az` không có trên máy. Em mở `https://portal.azure.com`. Trình duyệt chuyển sang trang Sign in của Microsoft, ô Email, phone, or Skype. Không có phiên Azure đang mở. Em không nhập tài khoản và không xem được trang VM, NIC hay public IP.

Vì không vào được console, em chưa tách được nguyên nhân là VM tắt, NIC, hay public IP. Em ghi rõ phần Application không có quyền console trong buổi kiểm tra này. Kết quả ping và cổng chỉ nói máy hoặc đường public không trả lời. Không đổi NSG.

Ảnh trang đăng nhập: [screenshots/azure-portal-signin-2026-12-29.png](screenshots/azure-portal-signin-2026-12-29.png).

### UAT Viewer, Operator, Admin

Hồ sơ đã công bố dùng U01–U08. Không điền U09, U10. Không có export Google Forms hay Microsoft Forms.

| Vai trò | Mã | Tác vụ đã giao | Kết quả trên phiếu |
| --- | --- | --- | --- |
| Viewer | U01, U02 | UT-01 đăng nhập, UT-02 chỉ ra máy chủ sự cố trên Dashboard | 4/4 Success |
| Operator | U03, U04, U05 | UT-03 Incident Timeline, UT-04 Manual LOW, UT-05 Request MEDIUM, UT-07 đọc Job và Verification | 12/12 Success |
| Admin | U06, U07, U08 | UT-06 Approval, UT-07 đọc Job và Verification | 6/6 Success |

| Chỉ số | Giá trị |
| --- | --- |
| Số người | 8 |
| Tác vụ đã giao | 22 |
| Task Success Rate | 100% (22/22) |
| Average Completion Time | 01:28 (88.45 giây) |
| Average Assistance | 0.18 (4/22) |
| Average Satisfaction | 4.58 (183/40) |

Bốn lần hỗ trợ: U01 UT-02, U02 UT-02, U04 UT-05, U06 UT-07.

Phiếu ghi ngày 18/12 Viewer, 19/12 Operator, 20/12 Admin. Các ngày đó chỉ nằm trên phiếu. Phiếu được điền 21/12 trong khoảng 12:05–12:42, rồi công bố lúc 12:46, commit `77afabb8104f2276f1d29f0cf0bd077a90eb6601`. Báo cáo tuần 13 tối 20/12 vẫn ghi chưa có người tham gia.

Chỗ phiếu chưa giao, giữ từ lần rà soát 27/12:

- Viewer chưa có tác vụ riêng để mở Alert, Incident và trạng thái máy chủ.
- Operator chưa có tác vụ Acknowledge riêng.
- Admin chưa có tác vụ từ chối Request và mở Audit Log.

Chiều 29/12 lab và portal đều không trả lời. Em không mời được người dùng chạy lại ba kịch bản. Em không tổ chức phiên mới và không điền thêm số. Hạn chế dữ liệu gốc giữ nguyên: không có Forms, ngày phiên chưa đối chiếu được bằng timestamp độc lập.

U05 góp ý nút bật tắt Auto Remediation. IMP-02 đã làm, commit `0e06bbaa27663f8bd6275a7f4aabff5006c7a00a` trên nhánh `application`. Ảnh 21/12: trước khi có nút, lúc 2:23:54 PM chỉ thấy nhãn Auto-remediation enabled; sau đó lúc 2:38 PM có Turn off khi đang bật và Turn on khi đang tắt. AZURE01 `nginx_down` trên các ảnh đó vẫn firing, SSH :22 is down. Các góp ý Dashboard, font màu, khác biệt Operator/Admin, nút quay lại và độ trễ trang chưa sửa.

Hồ sơ: [uat/](uat/), [uat-review.md](uat-review.md), [uat-timeline.md](uat-timeline.md), [uat-raw-data.csv](uat-raw-data.csv), [uat-feedback-and-improvements.md](uat-feedback-and-improvements.md).

### M06 phân tích bổ sung

54/135 = 40.00% là tỷ lệ job lab đã chạy, không phải công thức M06. Giữ số lịch sử đó để đối chiếu.

M06 theo cam kết, đơn vị incident: 36/117 = 30,77%. Mục tiêu ≥ 90%. Chưa đạt.

Đây là kết quả phân tích bổ sung ngày 28/12, sau khi hoàn thiện luận văn. Không thay số đã chốt trong luận văn.

Không loại incident thất bại, blocked, hay controlled failure để nâng tỷ lệ. MEDIUM và HIGH không vào mẫu số vì cần approval.

Chi tiết: [m06-remediation-analysis.md](m06-remediation-analysis.md), [remediation-job-details.csv](remediation-job-details.csv), [remediation-incident-summary.csv](remediation-incident-summary.csv).

### Bảng giờ làm việc

Thầy lưu ý tuần 13 chưa khai số giờ, và 6 commit tài liệu 16:06–16:10 bị đẩy gộp. Bảng dưới đây ghi giờ ước tính theo từng đầu việc. Em không suy giờ từ thời điểm commit. Em chưa có bảng giờ thực tế do em tự chấm từng buổi, nên không đổi nhãn ước tính thành giờ thực tế.

Tuần 13, Nguyễn Thế Gia Bảo:

| Ngày | Công việc | Số giờ | Kết quả |
| --- | --- | --- | --- |
| 17/12 | Bandit, pip-audit, coverage, CI/CD, số liệu remediation | 4 giờ (ước tính) | Suite 145 passed. Coverage 79% |
| 18/12 | UAT Viewer, U01 và U02 | 1 giờ (ước tính) | 4 tác vụ Success |
| 19/12 | UAT Operator, U03 đến U05 | 1,5 giờ (ước tính) | 12 tác vụ Success |
| 20/12 | UAT Admin U06 đến U08. Đo Manual và Auto trên WEB01 | 2,5 giờ (ước tính) | 6 tác vụ Success. Job 143, 144, 145 SUCCESS |
| 20/12 | Tổng hợp phiếu UAT | 1 giờ (ước tính) | 8 người, 22/22, Satisfaction 4.58 |
| 21/12 | Bổ sung feedback. Công tắc Auto-remediation. Chụp ảnh | 2,5 giờ (ước tính) | IMP-02, commit `0e06bba` |
| 20/12–21/12 | Viết tài liệu tuần 13 và nhật ký AI | 1,5 giờ (ước tính) | Báo cáo tuần 13 |
| | **Tổng tuần 13** | **14 giờ (ước tính)** | |

Sáu commit tài liệu 16:06–16:10 ngày 20/12 là một đợt đẩy tài liệu. Giờ viết tài liệu nằm ở dòng 1,5 giờ ước tính, không chia theo từng commit.

Tuần 14, đến chiều 29/12:

| Ngày | Công việc | Số giờ | Kết quả |
| --- | --- | --- | --- |
| 27/12 | Rà soát UAT với yêu cầu GVHD | 1,5 giờ (ước tính) | Dùng lại U01–U08. Ghi phần phiếu chưa giao |
| 27/12 | Lập bảng giờ tuần 13 và 14 | 0,5 giờ (ước tính) | Khung bảng |
| 27/12 | Rà soát Application trước bảo vệ | 1,5 giờ (ước tính) | Lab không tới được. Không sửa code |
| 27/12 | Soạn kịch bản demo | 1,5 giờ (ước tính) | 7 kịch bản |
| 28/12 | Timeline UAT, xuất phiếu, M06, nhật ký AI | 3 giờ (ước tính) | M06 = 36/117 = 30,77% |
| 29/12 | Điền giờ ước tính, đối chiếu chỗ luận văn UAT, chốt hồ sơ tuần 14 | 1 giờ (ước tính) | Hồ sơ trên nhánh `main` |
| 29/12 chiều | Kiểm tra lại M05, Azure Portal, UAT, luận văn. Viết báo cáo form tuần 13 | 2 giờ (ước tính) | M05 chưa đạt. Azure dừng ở trang đăng nhập. Báo cáo form tuần 13 |
| | Slide Application | Để sau | 7 slide chưa làm |
| | **Tổng tuần 14 đến 29/12 chiều** | **11 giờ (ước tính)** | Chưa gồm slide |

Bảng đầy đủ: [work-hours.md](work-hours.md).

### Rà soát Application ngày 27/12

Portal lúc đó chạy tại `http://localhost:5000`. SSO chuyển sang `login.microsoftonline.com`. Ba tài khoản lab viewer, operator, admin còn active.

| Vai trò | Audit Log | Users | Turn off Auto-remediation |
| --- | --- | --- | --- |
| Viewer | 403 | 403 | Không hiện nút |
| Operator | 200 | 403 | Không hiện nút |
| Admin | 200 | 200 | Hiện nút Turn off |

Lab ngày 27/12 không trả lời. `/healthz` lúc đó trả database ok. Database còn 145 job, 54 SUCCESS. INC-111, INC-118, INC-125, INC-126 vẫn OPEN. Em không đóng các incident này.

Ngày 29/12 portal đã tắt, nên em không rà lại giao diện. Chi tiết 27/12: [application-review.md](application-review.md).

### Chuẩn bị tuần cuối

Kịch bản demo đã viết: [demo-script.md](demo-script.md). Bảy kịch bản: SSO và RBAC, Monitoring, Auto-remediation, Manual Remediation, Approval, Verification, Audit Trail. Demo Monitoring và remediation chưa chạy được khi lab tắt.

`KLTN_draft.docx` ngày 23/12 đã có mục TÀI LIỆU THAM KHẢO. Phụ lục bản thảo đó vẫn ghi UAT chưa có người tham gia. File `KLTN_Muc_6.8_6.9_6.12_6.13_NguyenTheGiaBao.docx` cùng ngày đã ghi U01–U08, 22/22, 01:28, 0,18, 4,58.

Ngày 29/12 em được yêu cầu ghi bản PDF cuối đã có UAT ở trang 141, 143 và 165. Chiều 29/12 em không tìm thấy file PDF đó trên máy. Link SharePoint bản nhóm dừng ở trang Sign in. Em không mở lại được PDF trong buổi này.

Không tìm thấy phiếu kiểm tra trùng lặp. Em không chạy được hệ thống kiểm tra trùng lặp của trường.

Chi tiết: [thesis-prep.md](thesis-prep.md).

### Nhật ký AI

Nhật ký Application tuần 1–13 ghi Cursor (Grok). Gemini Argon 4 chỉ có trên nhật ký Infrastructure tuần 5 và tuần 6 của Đỗ Đặng Thái Bảo. Không gán tên đó cho Application.

Rà soát: [ai-usage-review.md](ai-usage-review.md).

## GitHub

Nhánh nộp form tuần của Application là `application`. Hồ sơ tuần 14 dạng ghi chú đã lên nhánh `main` trước buổi này. Bảng dưới ghi cả hai, không trộn SHA của hai nhánh.

| Kết quả | Commit message | Link | Commit |
| --- | --- | --- | --- |
| Công tắc Auto-remediation | Add an admin switch for Auto-remediation on the Alerts page. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/0e06bbaa27663f8bd6275a7f4aabff5006c7a00a/application | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/0e06bbaa27663f8bd6275a7f4aabff5006c7a00a |
| Code công tắc | Add an admin switch for Auto-remediation on the Alerts page. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/0e06bbaa27663f8bd6275a7f4aabff5006c7a00a/application/app/templates/alerts/list.html | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/0e06bbaa27663f8bd6275a7f4aabff5006c7a00a |
| Kế hoạch UAT trên main | docs: add user evaluation plan and task scenarios | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3d542880beba67f950d3ff0cb72faeb1096a9e17 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3d542880beba67f950d3ff0cb72faeb1096a9e17 |
| Công bố UAT 8 người trên main | Add anonymized user evaluation results and summary. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/77afabb8104f2276f1d29f0cf0bd077a90eb6601/docs/user-evaluation | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/77afabb8104f2276f1d29f0cf0bd077a90eb6601 |
| Hồ sơ tuần 14 trên main | Add the week 14 UAT timeline, M06 incident analysis, and AI usage review. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/9714a980f6b88112b26a41e37c67cd74d7a19c75/application/docs/week14 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/9714a980f6b88112b26a41e37c67cd74d7a19c75 |
| Chốt giờ và M06 trên main | docs: finalize week 14 application hours, thesis UAT notes, and M06 follow-up | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/46b98d9f9337ef1127f5d1e84064f139d0fe2ad9/application/docs/week14 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/46b98d9f9337ef1127f5d1e84064f139d0fe2ad9 |
| Link hồ sơ tuần 14 trên main | docs: link the finalized week 14 report to the hours and thesis update commits | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/fba15e675caa67f2b41f2d0b8508d68ef2ce9ca8/application/docs/week14 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/fba15e675caa67f2b41f2d0b8508d68ef2ce9ca8 |
| Báo cáo tuần 13 | Link the week 13 screenshots and report to their commit. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/9ce09e40003a368526af39a9b376f714149ecbad/application/docs/week13 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/9ce09e40003a368526af39a9b376f714149ecbad |
| Thư mục tuần 14 | Add the week 14 application report, hours table, and the 29/12 lab check. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/3b0614feb14f127c76996ce4922bd143cd676f28/application/docs/week14 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3b0614feb14f127c76996ce4922bd143cd676f28 |
| Báo cáo Word tuần 14 | Link the week 14 screenshots and report to their commit. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/66dccfc13204f5d08949fbed8926846680fe28d3/application/docs/week14/week-14-application.docx | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/66dccfc13204f5d08949fbed8926846680fe28d3 |
| Điền link tuần 14 | Link the week 14 screenshots and report to their commit. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/66dccfc13204f5d08949fbed8926846680fe28d3/application/docs/week14 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/66dccfc13204f5d08949fbed8926846680fe28d3 |
| Pipeline nhánh application | Link the week 14 screenshots and report to their commit. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/actions/runs/52473516720 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/66dccfc13204f5d08949fbed8926846680fe28d3 |
| Báo cáo tuần 14 trên main | docs: add the week 14 Word report and the 29/12 lab and Azure check | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/tree/dc8e64929f420d57111846ec029a4f72a4b34c1f/application/docs/week14 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/dc8e64929f420d57111846ec029a4f72a4b34c1f |
| Pipeline nhánh main | docs: add the week 14 Word report and the 29/12 lab and Azure check | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/actions/runs/52473724580 | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/dc8e64929f420d57111846ec029a4f72a4b34c1f |
| Ảnh trước công tắc | Add the week 14 application report, hours table, and the 29/12 lab check. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/3b0614feb14f127c76996ce4922bd143cd676f28/application/docs/week14/screenshots/alerts-before-switch.jpg | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3b0614feb14f127c76996ce4922bd143cd676f28 |
| Ảnh công tắc đang bật | Add the week 14 application report, hours table, and the 29/12 lab check. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/3b0614feb14f127c76996ce4922bd143cd676f28/application/docs/week14/screenshots/alerts-after-switch-on.jpg | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3b0614feb14f127c76996ce4922bd143cd676f28 |
| Ảnh công tắc đang tắt | Add the week 14 application report, hours table, and the 29/12 lab check. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/3b0614feb14f127c76996ce4922bd143cd676f28/application/docs/week14/screenshots/alerts-after-switch-off.jpg | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3b0614feb14f127c76996ce4922bd143cd676f28 |
| Ảnh Azure dừng ở đăng nhập | Add the week 14 application report, hours table, and the 29/12 lab check. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/3b0614feb14f127c76996ce4922bd143cd676f28/application/docs/week14/screenshots/azure-portal-signin-2026-12-29.png | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3b0614feb14f127c76996ce4922bd143cd676f28 |
| Bảng giờ | Add the week 14 application report, hours table, and the 29/12 lab check. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/3b0614feb14f127c76996ce4922bd143cd676f28/application/docs/week14/work-hours.md | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3b0614feb14f127c76996ce4922bd143cd676f28 |
| Kiểm tra lab 29/12 | Add the week 14 application report, hours table, and the 29/12 lab check. | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/blob/3b0614feb14f127c76996ce4922bd143cd676f28/application/docs/week14/lab-check-2026-12-29.md | https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/3b0614feb14f127c76996ce4922bd143cd676f28 |

## Luồng đã kiểm tra

- M05: chiều 29/12 lab và portal không chạy. Không có cửa sổ 24 giờ. Chưa xác nhận ≥ 99%.
- AZURE01: ping, cổng 22 và cổng 80 DOWN. Azure Portal dừng ở trang Sign in. Chưa tách VM, NIC, public IP. NSG không bị đổi.
- UAT: giữ 8 người, 22/22, 01:28, 0.18, 4.58. Không điền số mới. Không có phiên bổ sung ngày 29/12.
- Viewer chưa có tác vụ riêng Alert, Incident, trạng thái máy chủ. Operator chưa có Acknowledge riêng. Admin chưa có từ chối Request và Audit Log riêng.
- IMP-02: ảnh 21/12 cho thấy nút Turn off và Turn on. Commit `0e06bba`.
- M06 phân tích bổ sung 28/12: 36/117 = 30,77%. Chưa đạt 90%. Giữ 54/135 để đối chiếu.
- Bảng giờ tuần 13: 14 giờ (ước tính). Tuần 14 đến chiều 29/12: 11 giờ (ước tính), chưa gồm slide.
- INC-111, INC-118, INC-125, INC-126 vẫn OPEN theo lần rà 27/12. Không đóng để làm đẹp lịch sử.
- Không chạy lại suite. Số tuần 13 giữ nguyên: 145 passed.
- Không có ảnh lab 24 giờ. Không có ảnh console Azure.
- Kiểm tra trùng lặp chưa có phiếu. Slide để sau.

## Ảnh test case

![21/12 2:23:54 PM. Admin trên Alerts. Chỉ có nhãn Auto-remediation enabled. Chưa có nút Turn off. AZURE01 nginx_down firing, SSH :22 is down.](screenshots/alerts-before-switch.jpg)

![21/12 2:38:36 PM. Banner Auto-remediation is on, LOW actions can run automatically. Admin thấy nút Turn off.](screenshots/alerts-after-switch-on.jpg)

![21/12 2:38:22 PM. Banner Auto-remediation is off. Monitoring and incidents continue. Admin thấy nút Turn on. AZURE01 nginx_down vẫn firing.](screenshots/alerts-after-switch-off.jpg)

![29/12. Mở portal.azure.com thì dừng ở trang Sign in của Microsoft. Chưa vào được trang VM, NIC hay public IP.](screenshots/azure-portal-signin-2026-12-29.png)

![29/12. Trình duyệt báo Connection Failed, ERR_CONNECTION_REFUSED khi mở cổng portal. Ảnh không hiện thanh địa chỉ. TCP cùng buổi ghi 127.0.0.1:5000 DOWN.](screenshots/portal-5000-down-2026-12-29.png)

## Khai báo sử dụng AI

Công cụ: Cursor (Grok), dùng khi đối phiếu UAT, đối database, và khi viết báo cáo.

Mục đích: Rà soát UAT, giải thích hạn chế dữ liệu gốc, phân tích M06 theo incident, lập bảng giờ ước tính, và dựng báo cáo tuần 14 theo form tuần 13.

Commit công tắc tuần 14 liên quan: https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/0e06bbaa27663f8bd6275a7f4aabff5006c7a00a.

AI gợi ý không điền số UAT giả, không kết luận M05 khi lab đang tắt, và không ghi nguyên nhân VM, NIC hay public IP khi Azure Portal dừng ở trang đăng nhập.

Phần em tự làm: Em đối phiếu U01–U08, đối 145 job, kiểm tra ping và cổng ngày 29/12, mở Azure Portal đến trang đăng nhập, đối ba ảnh công tắc. Em chịu trách nhiệm về số liệu và nội dung báo cáo này.

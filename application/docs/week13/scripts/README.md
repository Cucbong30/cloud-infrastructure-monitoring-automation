# Script tuần 13

`export_remediation_metrics.py` ghi `metrics/remediation-metrics.csv` và `metrics/remediation-summary.csv`. MTTD lấy `incident.opened_at` trừ `alert.starts_at`. Alert dùng lại giữ `starts_at` cũ, nên số trong vòng một giờ không gồm buổi 20/12.

`secret_scan.py` quét file Git, không in giá trị khớp.

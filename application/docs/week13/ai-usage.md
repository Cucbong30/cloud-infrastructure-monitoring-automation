# Khai báo sử dụng AI — tuần 13

Công cụ: Cursor (Grok), dùng khi viết code và khi đối database.

Mục đích: Nhờ tách container down khỏi Docker service down, xuất CSV MTTD và MTTR, và dựng workflow kiểm tra trước khi deploy.

Commit code: https://github.com/Cucbong30/cloud-infrastructure-monitoring-automation/commit/6d38c778b4773e83a1111d0b9c48aaa73eaba0f2.

AI gợi ý không lấy `starts_at` của alert cũ làm MTTD của buổi đo tối 20/12, và không kết luận M05 khi audit không có đủ 24 giờ.

Phần em tự làm: Em đối job 132 đến 145, chạy lại hai test phân loại, đo ping và cổng AZURE01 từ laptop, đối 12 ảnh, chạy Bandit, pip-audit và suite. INC-111 vẫn OPEN. Em chịu trách nhiệm về mã nguồn, số liệu lab và nội dung báo cáo này.

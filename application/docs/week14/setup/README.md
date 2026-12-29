# Setup tuần 14

Portal Flask chạy local, SQLite `instance/portal.db`. Cách mở khi portal đang tắt:

```text
$env:FLASK_APP = "wsgi"
$env:FLASK_DEBUG = "0"
.\.venv\Scripts\flask.exe run --host 127.0.0.1 --port 5000
```

Ngày 27/12 lab không trả lời. Ngày 29/12 lúc 14:26, cổng `127.0.0.1:5000` DOWN, AZURE01 cổng 22 và 80 DOWN, MON01 và WEB01 cổng 22 DOWN. Cần Infra bật lại lab trước khi demo hoặc thu M05.

Không ghi mật khẩu vào file này.

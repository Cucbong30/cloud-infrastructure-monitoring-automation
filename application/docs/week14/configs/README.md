# Config tuần 14

Không đổi `.env`. Không commit client secret, mật khẩu vault hay khóa SSH.

Các giá trị cần khi lab bật lại:

| Mục | Giá trị cần có |
| --- | --- |
| `AUTOMATION_EXECUTOR` | `ansible` |
| `AUTO_REMEDIATION_ENABLED` | `true` |
| Công tắc portal `auto_remediation_enabled` | `true` |
| `PROMETHEUS_BASE_URL` | `http://192.168.10.10:9090` |
| `ANSIBLE_CONTROLLER_HOST` | `192.168.10.10` |

Công tắc Auto-remediation trên trang Alerts đã có từ commit `0e06bba`. Tuần 14 không đổi code.

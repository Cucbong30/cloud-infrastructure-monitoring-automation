# Production Playbook Verification

## Mục đích

Theo góp ý của GVHD ở tuần 11, thực hiện xác minh lại nội dung của ba Production Playbook trực tiếp trên MON01 và đối chiếu với phiên bản lưu trữ trên GitHub, thay vì chỉ dựa vào ảnh chụp SHA-256 trước đó.

## Môi trường thực hiện

- Management Server: MON01
- Hostname: mon01-server
- Thời gian: 15/12/2026, 21:19 (UTC+7)
- GitHub Branch: infra
- Local Directory: `/home/bong/ansible/playbooks/`
- Repository Directory: `infrastructure/docs/week10/playbooks/production/`

## Thực hiện

Tính SHA-256 trực tiếp từ các Playbook đang lưu trên MON01:

```bash
cd /home/bong/ansible/playbooks/

sha256sum \
restart-docker-service.yml \
restart-azure-nginx.yml \
reboot-azure01.yml
```

Đọc trực tiếp nội dung tương ứng trên GitHub branch `infra`, giải mã dữ liệu Base64 và tính SHA-256 trên nội dung gốc của từng file.

## Kết quả SHA-256

### restart-docker-service.yml

MON01 và GitHub:

```text
dd55b9363176b36f5efe1f61335a8b114c73e51f800bc9bd06bd50d135fc4aa7
```

### restart-azure-nginx.yml

MON01 và GitHub:

```text
fc222c5680dc89a2e8abc31f5d000dcea17e22139f8c6592a587f672b87f3ba8
```

### reboot-azure01.yml

MON01 và GitHub:

```text
4af61afea40e18e56bc85e3eac8c9de310c1e98814484d527e084090cf4120b1
```

## Kết quả đối chiếu

| Playbook | Target | SHA-256 Comparison | Result |
|---|---|---|---|
| restart-docker-service.yml | APP01 | MATCH | PASS |
| restart-azure-nginx.yml | AZURE01 | MATCH | PASS |
| reboot-azure01.yml | AZURE01 | MATCH | PASS |

## Kết luận

Kết quả đối chiếu xác nhận 3/3 Production Playbook trên MON01 có nội dung trùng khớp hoàn toàn với phiên bản trên GitHub.

Không phát hiện sự khác biệt hoặc thay đổi ngoài phiên bản đã đồng bộ ở tuần 11.

Không cần cập nhật lại Playbook hoặc thay đổi cấu hình Ansible.

Kết quả xác minh: **3/3 PASS**.

Hoàn thành nội dung xác minh trực tiếp Production Playbook theo góp ý của GVHD.

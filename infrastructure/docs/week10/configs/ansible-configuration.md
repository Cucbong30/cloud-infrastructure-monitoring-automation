# Week 10 – Ansible Configuration

## 1. Objective

Hỗ trợ Application thực thi Ansible Playbook ở chế độ non-interactive, không yêu cầu nhập Vault password.

## 2. Configuration

File: `/home/bong/.ansible.cfg`

```ini
[defaults]
inventory = /etc/ansible/hosts
vault_password_file = /home/bong/.ansible/.vault_pass
```

## 3. File Permissions

| File / Directory | Permission |
|---|---|
| ~/.ansible/ | 700 |
| ~/.ansible/.vault_pass | 600 |

Không lưu Vault password, SSH Private Key hoặc credential lên GitHub.

## 4. Validation

```bash
ansible WIN01 -m ansible.windows.win_ping

ansible-playbook /home/bong/ansible/playbooks/restart-windows-exporter.yml
```

| Test | Result |
|---|---|
| Automatic Vault Authentication | PASS |
| Windows Connectivity | PASS |
| Non-interactive Execution | PASS |
| Windows Exporter Recovery | PASS |

**Status: Completed.**

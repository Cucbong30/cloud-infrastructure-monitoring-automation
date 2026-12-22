# Deployed Environment

## 1. Môi trường triển khai

Hệ thống được triển khai trong môi trường Hybrid Cloud,
kết hợp hạ tầng On-premises và Microsoft Azure.

| Node | IP Address | Thành phần triển khai |
|---|---|---|
| MGMT01 | 192.168.10.5 | Tailscale Subnet Router |
| MON01 | 192.168.10.10 | Prometheus, Grafana, Alertmanager, Ansible |
| WEB01 | 192.168.10.11 | Nginx, Node Exporter |
| APP01 | 192.168.10.12 | Docker, Application Container, Node Exporter |
| WIN01 | 192.168.10.13 | Windows Exporter, WinRM |
| AZURE01 | 20.243.24.91 | Azure VM, Nginx, Node Exporter |
| Application Laptop | localhost | Flask Portal, SQLite |

## 2. Deployment Endpoints

| Thành phần | URL |
|---|---|
| Operations Portal | http://localhost:5000 |
| Prometheus | http://192.168.10.10:9090 |
| Grafana | http://192.168.10.10:3000 |
| Alertmanager | http://192.168.10.10:9093 |
| WEB01 | http://192.168.10.11 |
| APP01 | http://192.168.10.12:8080 |
| AZURE01 | http://20.243.24.91 |

## 3. Truy cập môi trường

- Các dịch vụ On-premises được truy cập qua mạng nội bộ hoặc Tailscale.
- Operations Portal được triển khai tại máy chạy Application.
- AZURE01 sử dụng Public IP và Azure Network Security Group.
- Các endpoint nội bộ không được công khai trên Internet.

## 4. Công nghệ triển khai

- VMware.
- Microsoft Azure.
- Docker.
- Ansible.
- Prometheus, Grafana và Alertmanager.
- Flask và SQLite.
- Microsoft Entra ID.

## 5. Tài liệu triển khai

- [Deployment Diagram](../requirements-and-design/diagrams/deployment-diagram.md)
- [Network Topology](../requirements-and-design/diagrams/network-topology.md)
- [Infrastructure Documentation](../../infrastructure/docs)
- [Application Documentation](../../application/README.md)

## 6. Trạng thái triển khai

Hệ thống đã được triển khai và kiểm thử thực tế
trong môi trường Lab Hybrid Cloud.

Các vấn đề về độ ổn định kết nối AZURE01 được
ghi nhận trong tài liệu kiểm thử hạ tầng.

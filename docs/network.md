# Mạng VirtualBox

## Mô hình

Mỗi máy ảo (VM) sử dụng hai bộ điều hợp mạng (Adapter):

1. Adapter 1: NAT để Ubuntu truy cập Internet khi cập nhật hệ thống hoặc cài đặt các gói cần thiết.
2. Adapter 2: Host-only để máy tính chủ (Host) và bốn máy ảo trao đổi dữ liệu trong mạng phòng lab.

Chọn cùng một mạng Host-only cho cả bốn máy ảo. Mạng đang sử dụng có dải địa chỉ 192.168.56.0/24; kiểm tra địa chỉ IP thực tế trên từng máy, không tự gán địa chỉ theo ví dụ.

## Kiểm tra trên từng máy ảo

```bash
hostname
ip -4 addr
ip route
```

## Kiểm tra kết nối nội bộ

Từ máy ảo monitor-01, ping từng máy đích bằng địa chỉ IP Host-only:

```bash
ping -c 4 192.168.56.106
ping -c 4 192.168.56.104
ping -c 4 192.168.56.105
```

## Cổng dịch vụ

- InfluxDB: TCP 8086 cho phép các máy ảo kết nối đến monitor-01.
- Grafana: TCP 3000 cho phép máy tính chủ hoặc mạng được cấp quyền truy cập.

Chỉ cho phép truy cập trong phạm vi mạng phòng lab; không mở trực tiếp các dịch vụ ra Internet.

- InfluxDB UI: http://192.168.56.101:8086
- Grafana UI: http://192.168.56.101:3000

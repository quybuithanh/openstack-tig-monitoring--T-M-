# TIG Stack Monitoring Lab

Bài tập lớn mô phỏng giám sát hạ tầng Linux bằng Telegraf, InfluxDB và Grafana trên VirtualBox.

## Mô hình

```
Máy Windows (host)
  |-- VirtualBox NAT (Internet để tải và cập nhật)
   -- VirtualBox Host-only: 192.168.56.0/24
        |-- monitor-01: InfluxDB :8086, Grafana :3000, Telegraf
        |-- target-01: Telegraf
        |-- target-02: Telegraf
         -- target-03: Telegraf
```

## Danh sách VM

| Hostname   | Vai trò                                   | IP Host-only   | Trạng thái       |
| ---------- | ----------------------------------------- | -------------- | ---------------- |
| monitor-01 | Máy giám sát, InfluxDB, Grafana, Telegraf | 192.168.56.101 |                  |
| target-01  | Máy mục tiêu, Telegraf                    | 192.168.56.106 | Đã kiểm tra ping |
| target-02  | Máy mục tiêu, Telegraf                    | 192.168.56.107 | Đã kiểm tra ping |
| target-03  | Máy mục tiêu, Telegraf                    | 192.168.56.108 | Đã kiểm tra ping |

## Phiên bản

- Ubuntu Server: 24.04 LTS (cần xác nhận trên từng VM).
- InfluxDB OSS: 2.x.
- Telegraf: 1.x.
- Grafana OSS: stable từ kho chính thức.

## Bắt đầu

1. Đọc [hướng dẫn mạng](docs/network.md).
2. Đọc [hướng dẫn TIG](docs/setup-tig.md).
3. Dùng [cấu hình Telegraf mau](telegraf/telegraf.conf.example).

## Bảo mật

- Không commit API token, mật khẩu, SSH private key, ISO hay đĩa ảo VM.
- Telegraf chỉ cần token có quyền Write trên bucket cần ghi.

1. Cài VirtualBox trên máy tính và chuẩn bị Ubuntu Server 24.04 LTS.
2. Tạo các VM: monitor-01, target-01, target-02, target-03.
   #Setup các VM:
   1. monitor-01
   - Chọn file IOS Ubuntu 24.04
   - HardWare: Base Memory (RAM): đặt 2048 MB, Processors (CPU): chọn 2 CPU
   - Hard Disk: chọn Create a Virtual Hard Disk Now rồi bấm Next.
   - Network: Adapter1: NAT, Adapter2: Host-only
   2. targer-01, target-02, target-03
   - Chọn file IOS Ubuntu 24.04
   - HardWare: Base Memory (RAM): đặt 2048 MB, Processors (CPU): chọn 2 CPU
   - Hard Disk: chọn Create a Virtual Hard Disk Now rồi bấm Next.
   - Network: Adapter1: Host-only, Adapter2: Host-only

   ##Điều khiển VM trên CMD ở window
   1. Ở trên từng VM chạy
      ```
      sudo apt update
      sudo apt install openssh-server
      sudo systemctl enable --now ssh
      sudo systemctl status ssh
      ```
   2. Mở CMD ở window
      ```
      ssh <username>@<IP-HOST-ONLY>
      ```

3. Kiểm tra trên từng máy

   ```
   hostname
   ip -4 addr
   ip route
   ```

4. Kiểm tra kết nối
   Từ monitor-01, ping từng máy target bằng địa chỉ IP Host-only:
   `    ping -c 4 192.168.56.103
ping -c 4 192.168.56.104
ping -c 4 192.168.56.105`

5. Bật IP 192.xxx

   ```
   sudo netplan set ethernets.enp0s8.dhcp4=true
   sudo netplan apply
   ```

6. Kết nối target đến InfluxDB

   ```
   ping -c 3 <IP-Host-only-monitor-01>
   curl http://<IP-Host-only-monitor-01>:8086/health
   ```

   ```
   Cài Telegraf
   sudo apt update
   sudo apt install -y curl gpg
   cd ~
   curl --location --output influxdata-archive.key https://repos.influxdata.com/influxdata-archive.key
   ```

   ```
   Thêm khóa và kho:
   sudo install -d -m 0755 /etc/apt/keyrings

   gpg --dearmor < ~/influxdata-archive.key | sudo tee /etc/apt/keyringsinfluxdata-archive.gpg > /dev/null

   echo 'deb [signed-by=/etc/apt/keyrings/influxdata-archive.gpg] https://repos.influxdata.com/debian stable main' | sudo tee /etc/apt/sources.list.d/influxdata.list
   ```

   ```
   sudo apt update
   sudo apt install telegraf
   Chọn install the package maintainer’s version để dùng cấu hình kho InfluxData mới.
   ```

   ```
   sudo apt update
   sudo apt install telegraf
   ```

   ```
   Kiểm tra cài đặt: telegraf --version
   Tạo cấu hình riêng cho target-xx: sudo nano /etc/telegraf/telegraf.d/tig.conf
   Nhập cấu hình: (docs/CauHinh.md).
   ```

   ```
   Khởi động và xem log:
   sudo systemctl enable --now telegraf
   sudo systemctl restart telegraf
   sudo systemctl status telegraf
   ```

7. Cài Grafana trên monitor-01 (http://192.168.56.101:3000)

   ```
   sudo apt-get install -y apt-transport-https wget gnupg
   sudo mkdir -p /etc/apt/keyrings
   sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
   sudo chmod 644 /etc/apt/keyrings/grafana.asc

   echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list

   sudo apt-get update
   sudo apt-get install grafana
   sudo systemctl enable --now grafana-server
   sudo systemctl status grafana-server
   Mở: http://192.168.56.101:3000
   ```

1. Mở 4 VM

2. Kiểm tra ip

3. Trên monitor-01
   `Kiểm tra dịch vụ:
sudo systemctl status influxdb
sudo systemctl status grafana-server
sudo systemctl status telegraf
Nếu dịch vụ không chạy:
sudo systemctl start influxdb
sudo systemctl start grafana-server
sudo systemctl start telegraf`

4. Trên từng target, kiểm tra Telegraf:
   `sudo systemctl status telegraf`

5. Trên Windows, mở Grafana tại:
`http://<IP-Host-only-monitor-01>:3000`

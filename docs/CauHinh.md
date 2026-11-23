[agent]
interval = "10s"
flush_interval = "10s"
hostname = "target-xx"

[[inputs.cpu]]
percpu = true
totalcpu = true
collect_cpu_time = false
report_active = true

[[inputs.mem]]
[[inputs.disk]]
[[inputs.diskio]]
[[inputs.system]]
[[inputs.net]]

[[outputs.influxdb_v2]]
urls = ["http://192.168.56.101:8086"]
token = "TOKEN_DA_LUU_RIENG"
organization = "lab"
bucket = "system_metrics"

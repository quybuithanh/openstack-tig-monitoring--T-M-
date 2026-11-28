1. CPU usage

- Mỗi đường thể hiện tỉ lệ sử dụng CPU của một VM theo thời gian.
- Ví dụ, đường target-01 tại một thời điểm là phần trăm CPU mà VM target-01 đang sử dụng lúc đó.

2. RAM used

- Biểu đồ RAM cho biết phần trăm bộ nhớ RAM đang sử dụng của mỗi VM theo thời gian.
- Ví dụ, đường monitor-01 ở khoảng 40% nghĩa là tại thời điểm đó máy giám sát đang dùng khoảng 40% RAM được cấp cho VM.

3. Disk used

- Biểu đồ Disk used cho biết phần trăm dung lượng đã dùng trên phân vùng gốc / của mỗi VM theo thời gian.
- Ví dụ, nếu đường target-01 ở mức 15%, nghĩa là khoảng 15% dung lượng của phân vùng / trên VM đó đang được sử dụng. Biểu đồ hiện không thể hiện số GB còn trống; nó dùng phần trăm để dễ so sánh giữa các VM.

4. Network traffic

- Biểu đồ Network traffic thể hiện tốc độ dữ liệu mạng gửi và nhận qua các giao diện của bốn VM theo thời gian. Biểu đồ hiện giữ cả hai giao diện của mỗi máy, gồm NAT và Host-only.
- Ví dụ, target-01 / enp0s3 / bytes_recv là tốc độ dữ liệu mà giao diện enp0s3 của target-01 nhận tại từng thời điểm.

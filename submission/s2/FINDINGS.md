# S2 — Chạy song song, shard và autoscaling

**Dự đoán và phân tích do AI hỗ trợ; không trình bày là dự đoán tự viết của học viên.** Dự đoán được lưu ở commit `b35953e` trước matrix; không chỉnh sau đo. Code S2 ở commit `ad19fd6`, policy được sửa đơn vị ở `08939f5` trước mô phỏng.

## Dự đoán so với phép đo (8 worker)

| Workload | Mode | Dự đoán | Đo | Đo − dự đoán |
|---|---|---:|---:|---:|
| w1 | threads | 0.90× | 1.03× | +0.13× |
| w1 | processes | 3.00× | 2.33× | -0.67× |
| w1 | async | 1.00× | 0.96× | -0.04× |
| w2 | threads | 3.50× | 4.38× | +0.88× |
| w2 | processes | 2.50× | 1.81× | -0.69× |
| w2 | async | 1.00× | 1.07× | +0.07× |
| w3 | threads | 6.00× | 8.05× | +2.05× |
| w3 | processes | 3.00× | 5.53× | +2.53× |
| w3 | async | 7.00× | 7.70× | +0.70× |

W1 giữ GIL nên threads gần tuần tự; processes nhanh hơn nhưng spawn, lập lịch và chia sẻ CPU khiến không đạt 8×. W2 xử lý khối lớn trong C và nhả GIL: threads vượt dự đoán; processes bị phí startup/copy/import nên thấp hơn kỳ vọng. Async W1/W2 vẫn gọi CPU function đồng bộ trong event loop, không tạo CPU parallelism. W3 nhả CPU khi chờ IO nên threads/async gần 8×; processes cũng chồng lấp IO nhưng tốn khởi động. Sai số >1× của một số chế độ không có nghĩa tốc độ tuyến tính hay kết quả đảm bảo cho tải khác.

## Spawn và async

Pool chỉ khởi tạo trong `if __name__ == '__main__'`; hàm gửi sang process là hàm top-level có thể pickle, dùng context `spawn`. `asyncio.Semaphore` giới hạn số request in flight; `gather` giữ thứ tự đầu vào. Đã kiểm input rỗng, thứ tự và concurrency. [Matrix](../../results/s2/matrix.json) đủ 12/12 ô; các số là một lượt đo, không phải phân phối nhiều lần chạy.

## Amdahl

Fit bình phương sai số trên speedup bằng grid s∈[0,1], bước 0,0001 cho `S(n)=1/(s+(1-s)/n)` cho **s=0.2129**. Thời gian process n=1/2/4/8: 1: 3.8884s, 2: 1.9784s, 4: 1.1931s, 8: 1.4089s. Đây là tỷ lệ tuần tự hiệu dụng của workload + overhead, không phải phép đo riêng GIL.

Đường đo không đơn điệu: 8 process chậm hơn 4. Mô hình Amdahl đơn giản giả định overhead không đổi nên không mô tả đầy đủ spawn, tranh chấp tài nguyên và tải nền. Không dùng s này làm hằng số cho mọi workload.

## Sharding

Khóa là toàn bộ parcel ID; SHA-256 cho cùng ánh xạ giữa process, khác `hash()` có randomization theo process. [Shard](../../results/s2/shard.json): 6000 kiện đúng một lần, missing 0, duplicates 0, imbalance 1.0307. Hash phân tán không bảo đảm cân bằng tuyệt đối, và đổi n worker cần chiến lược rebalance ở hệ thống thật.

## CPU so với queue

Cùng seed 1841 và cold start 0.3926s lấy từ S1 đã export; **đây là mô phỏng replay**, không nhận là benchmark cluster sản xuất.

| Metric | CPU | Queue |
|---|---:|---:|
| p95 wait s | 189.000 | 2.000 |
| Worker-seconds | 274.0 | 575.0 |
| Late task-seconds | 205538.0 | 0.0 |
| Cost = worker-s + 0.2×late-task-s | 41381.60 | 575.00 |
| Scale changes | 0 | 9 |

CPU chỉ phản ánh ~15% utilization khi worker IO bận, nên tín hiệu thấp dù backlog cao. Queue policy ước tính arrivals từ thay đổi backlog + ready×capacity khi còn backlog; không dùng số in-flight như task/giây; làm mượt 50%, cộng phần backlog cần xử lý trong horizon=max(cold,5s), target utilization 80%. Desired là tổng capacity gồm starting worker, không cộng starting hai lần; giữ khuyến nghị cao trong max(30s,cold) trước scale down. Tải burst ngắn hơn cold có thể khiến worker đến muộn và tăng chi phí. Mục tiêu giảm latency và chi phí không bảo đảm thắng mọi seed; xem kết quả public grader, không sửa theo một seed cố định.

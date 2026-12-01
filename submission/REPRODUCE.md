# Tái lập môi trường và phép đo

Root local: `D:/VinAI/K5-L3L4-Track2-Day17-CanXuanNghia-2A202603805-GPU-Platform`.

Python 3.12.16 từ D:/VinAI/.tools; `.venv` riêng. Lưu danh sách phiên bản trong `environment-lock.txt`. Máy cần NVIDIA driver tương thích CUDA12.8 và GPU ≥6GB để dùng môi trường này. Driver đã có trước, không cài mới. Không cần CUDA Toolkit hệ thống cho wheel dựng sẵn.

```powershell
# Tại root repo, sau khi tạo venv bằng Python3.12:
.\.venv\Scripts\python.exe -m ensurepip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install torch==2.11.0 torchvision==0.26.0 --index-url https://download.pytorch.org/whl/cu128
.\.venv\Scripts\python.exe -X utf8 run.py check env
.\.venv\Scripts\python.exe -X utf8 run.py check local
.\.venv\Scripts\python.exe -X utf8 run.py status
.\.venv\Scripts\python.exe -X utf8 run.py s3 check
.\.venv\Scripts\python.exe -X utf8 run.py grade
```

Dùng `-X utf8` trên Windows để tránh lỗi console cp1252 với dấu kiểm. Kiểm thư mục root trước khi chạy; không chạy từ notebook cwd khác.

Dữ liệu do `run.py s1 data` tạo subset cân bằng seed17, 10k train/2k test. Nguồn gốc CIFAR10 Toronto tải chậm; mirror Brainchip cũng chậm; archive cuối cùng tải từ https://huggingface.co/datasets/liangnanying/cifar-10-python/resolve/main/cifar-10-python.tar.gz (được hướng dẫn Kornia dẫn tới), chỉ được chấp nhận khi MD5 khớp `torchvision.datasets.CIFAR10.tgz_md5` (c58f30108f718f92721af3b95e74349a). Script chuẩn bị của đề giữ nguyên. File dữ liệu và checkpoint không commit.

Để tái lập từng tag S1, checkout commit tương ứng trong `EXPERIMENT_LOG.md` ở một clone khác rồi chạy benchmark với tag mới, tránh ghi đè raw JSON cũ. Giữ nguyên `submission/student.txt`. Không thay đổi predictions sau matrix; dự đoán gốc ở commit b35953e có ghi rõ AI hỗ trợ. Không dùng JSON fixture làm số đo thật.

Manifest S3 là thiết kế; không chạy kubectl apply trước khi build API image, pin vLLM digest, cài KEDA/Prometheus và cung cấp GPU Linux cluster. Không có cloud resource hoặc chi phí thực tế được tạo trong bài này.

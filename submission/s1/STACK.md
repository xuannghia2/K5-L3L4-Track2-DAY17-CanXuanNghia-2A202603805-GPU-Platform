# Stack thực tế

AI hỗ trợ tổng hợp từ [env.json](../../results/env.json), không có cài mới driver hoặc CUDA Toolkit.

```text
NVIDIA GeForce RTX 3050 6GB Laptop GPU — compute capability [8, 6]
  → NVIDIA driver 577.05
  → PyTorch wheel CUDA runtime 12.8
  → cuDNN 91900
  → PyTorch 2.11.0+cu128 / torchvision
  → ResNet-18, 10 lớp, ảnh 64×64, FP32 baseline
```

Python 3.12.16, Windows 11; VRAM 6144 MiB. `nvidia-smi` thể hiện khả năng driver; `torch.version.cuda` thể hiện runtime của wheel. Hai số không bắt buộc giống nhau. CUDA Toolkit hệ thống không cần cho việc dùng wheel dựng sẵn.

Nếu runtime wheel yêu cầu driver mới hơn driver hỗ trợ, khởi tạo CUDA có thể thất bại với lỗi driver không đủ mới; đây là tương thích tầng driver/runtime, không phải lỗi dữ liệu hay loss. Phải kiểm bảng tương thích của phiên bản cụ thể, không dựa riêng vào tên CUDA trên máy.

Binary chỉ có mã native `sm_90`, không có PTX hoặc mã cho GPU này, không thể chạy kernel trên GPU có capability [8, 6]; có thể báo `no kernel image is available for execution on the device`. Nếu có PTX thích hợp thì kết luận cần xét cơ chế JIT, không coi mọi binary đều chỉ chứa một kiến trúc.

Dữ liệu: CIFAR-10 qua torchvision, subset cân bằng 10.000 train / 2.000 test, seed dữ liệu 17 theo harness. Không nhận điểm bonus tự cài driver vì driver đã có sẵn.

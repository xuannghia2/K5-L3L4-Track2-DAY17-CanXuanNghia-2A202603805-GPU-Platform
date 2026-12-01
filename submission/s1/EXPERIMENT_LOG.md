# Nhật ký thí nghiệm S1 (AI hỗ trợ)

Baseline profile: data wait=10.6944ms; move+compute=36.4457ms. Baseline đã đo trước các sửa đổi dưới đây.

## sync_less — ghi trước sửa/đo (2026-12-01T09:37:07.495462+00:00)

Parent baseline. Move+compute chiếm phần lớn thời gian; mỗi loss.item() đồng bộ GPU với CPU. Giả thuyết: giữ loss tensor detach và chỉ chuyển về CPU cuối epoch giảm synchronization; print vẫn đồng bộ mỗi100step. Không đổi batch, precision, optimizer hoặc dữ liệu.

## workers2 — ghi trước sửa/đo (2026-12-01T09:37:50.292393+00:00)

Parent sync_less. Data preprocessing dùng PIL/ToTensor trên CPU. Thử duy nhất num_workers=2 để overlap CPU/GPU; Windows spawn và import torch có thể tăng cold start và khiến dữ liệu nhỏ chạy chậm hơn. Đây là giả thuyết kiểm chứng, không bảo đảm tốt hơn.

## amp — ghi trước sửa/đo (2026-12-01T09:39:06.536449+00:00)

Quay về parent sync_less (bỏ riêng thử nghiệm workers2), rồi đổi một chiến lược: mixed precision CUDA cho train/infer. Baseline FP32 compute chiếm phần lớn; RTX3050 có tensor cores, AMP có thể giảm compute. GradScaler giữ gradient nhỏ; benchmark sẽ kiểm prediction agreement và loss thay vì giả định đúng.

## infer128 — ghi trước sửa/đo (2026-12-01T09:40:05.666055+00:00)

Parent amp. Inference batch16 có nhiều kernel launch nhỏ; tăng riêng INFER_BATCH lên128 để tăng GPU utilization. Train batch và optimizer giữ nguyên. Giả thuyết throughput tăng nhưng p95 mỗi batch và VRAM có thể tăng; cần kiểm agreement và cold của lượt này.

## channels_last — ghi trước sửa/đo (2026-12-01T09:41:01.919983+00:00)

Parent infer128. Thử duy nhất memory format channels_last cho model và tensor vào GPU, giữ AMP/batch như cũ. Giả thuyết convolution FP16 tận dụng layout tốt hơn; chi phí đổi layout có thể triệt tiêu lợi ích trên ảnh64x64. Giữ lượt này kể cả không nhanh hơn.

## Chọn cấu hình cuối

Chọn infer128 từ commit 5f62cd1c43b20c78edaf8848936f9a3b5b99aa00, inference 1678.9127img/s, agreement 1.0000; cao nhất trong các lượt hợp lệ và đạt loss guard. Khôi phục đúng source SHA trong JSON; không sửa raw kết quả.

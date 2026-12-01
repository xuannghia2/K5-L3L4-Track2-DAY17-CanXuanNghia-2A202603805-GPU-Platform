# Nhật ký thí nghiệm S1 (AI hỗ trợ)

Baseline profile: data wait=10.6944ms; move+compute=36.4457ms. Baseline đã đo trước các sửa đổi dưới đây.

## sync_less — ghi trước sửa/đo (2026-12-01T09:37:07.495462+00:00)

Parent baseline. Move+compute chiếm phần lớn thời gian; mỗi loss.item() đồng bộ GPU với CPU. Giả thuyết: giữ loss tensor detach và chỉ chuyển về CPU cuối epoch giảm synchronization; print vẫn đồng bộ mỗi100step. Không đổi batch, precision, optimizer hoặc dữ liệu.

## workers2 — ghi trước sửa/đo (2026-12-01T09:37:50.292393+00:00)

Parent sync_less. Data preprocessing dùng PIL/ToTensor trên CPU. Thử duy nhất num_workers=2 để overlap CPU/GPU; Windows spawn và import torch có thể tăng cold start và khiến dữ liệu nhỏ chạy chậm hơn. Đây là giả thuyết kiểm chứng, không bảo đảm tốt hơn.

## amp — ghi trước sửa/đo (2026-12-01T09:39:06.536449+00:00)

Quay về parent sync_less (bỏ riêng thử nghiệm workers2), rồi đổi một chiến lược: mixed precision CUDA cho train/infer. Baseline FP32 compute chiếm phần lớn; RTX3050 có tensor cores, AMP có thể giảm compute. GradScaler giữ gradient nhỏ; benchmark sẽ kiểm prediction agreement và loss thay vì giả định đúng.

# Nhật ký thí nghiệm S1 (AI hỗ trợ)

Baseline profile: data wait=10.6944ms; move+compute=36.4457ms. Baseline đã đo trước các sửa đổi dưới đây.

## sync_less — ghi trước sửa/đo (2026-12-01T09:37:07.495462+00:00)

Parent baseline. Move+compute chiếm phần lớn thời gian; mỗi loss.item() đồng bộ GPU với CPU. Giả thuyết: giữ loss tensor detach và chỉ chuyển về CPU cuối epoch giảm synchronization; print vẫn đồng bộ mỗi100step. Không đổi batch, precision, optimizer hoặc dữ liệu.

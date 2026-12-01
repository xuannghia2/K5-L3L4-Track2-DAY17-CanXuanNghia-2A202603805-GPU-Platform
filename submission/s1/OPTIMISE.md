# S1 — Tối ưu pipeline GPU

**AI hỗ trợ viết code, chạy thí nghiệm và phân tích theo yêu cầu người dùng.** Đây không phải phần trình bày tự viết của học viên; xem RULES.md trước khi dùng để nộp.

Baseline profile: chờ dữ liệu 10.694 ms/step; move + compute 36.446 ms/step. Median của 35 step sau warmup, không phải toàn bộ epoch. Profiler của đề dùng vòng FP32 cố định; không dùng nó để khẳng định tốc độ AMP.

| Tag | Train img/s | So baseline | Infer img/s | So baseline | p95 batch ms | Cold s | Agreement | Tail loss |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| amp | 380.86 | 0.92× | 771.49 | 0.88× | 14.09 | 0.253 | 0.9995 | 1.8477 |
| baseline | 415.80 | 1.00× | 879.16 | 1.00× | 11.02 | 0.311 | 0.9995 | 1.8666 |
| channels_last | 366.01 | 0.88× | 1646.48 | 1.87× | 15.30 | 0.408 | 1.0000 | 1.8630 |
| infer128 | 410.65 | 0.99× | 1678.91 | 1.91× | 20.80 | 0.393 | 1.0000 | 1.8477 |
| sync_less | 647.19 | 1.56× | 959.49 | 1.09× | 11.59 | 0.119 | 1.0000 | 1.8716 |
| workers2 | 352.05 | 0.85× | 153.86 | 0.18× | 7.56 | 11.007 | 1.0000 | 1.8747 |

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


## Đối chiếu source với raw benchmark

| Tag | SHA256 pipeline trong JSON | Commit chứa đúng code |
|---|---|---|
| amp | 4090e3b8f74d671c | fac22dc583b1a36ebb5630781e0cdf7922431cef |
| baseline | 39106c29a962b173 | 3a264d05f8d1266fe2b410249bae288c4d99179d |
| channels_last | 2cb3d69f57f6e71e | d77d05f7d44b09ecdb3175e37addb20b80c49d0c |
| infer128 | 45c8ef041bb7bb13 | af4838cf970b63953ff87aac05d28473c05bfc93 |
| sync_less | f1a067d0b85dc650 | a3aa22f9355a161ffb39cb4f0afc39dcf8420897 |
| workers2 | 279152f2842e83c5 | 29f3a776ceb2b2a8a4dfa141b24de5ba21a4071e |

Workers2 là phản ví dụ: so trực tiếp với sync_less, throughput inference đổi từ 959.49 xuống 153.86img/s, cold từ 0.119 lên 11.007s. DataLoader spawn/import/shutdown ở mỗi lượt lớn hơn lợi ích overlap cho tập nhỏ; p95 kernel/batch có thể tốt hơn trong khi end-to-end tệ đi. Vì vậy không chọn chỉ bằng p95 compute.

Tag xuất: **bench_infer128.json**. Chọn theo inference throughput trong các lượt hợp lệ, agreement ≥98%; xem loss guard và giới hạn ở kết quả chấm. p95 là latency tính một batch sau truyền dữ liệu, throughput là end-to-end có chuẩn bị dữ liệu. Vì vậy không lấy nghịch đảo hai chỉ số này thay cho nhau.

Mỗi tag chỉ chạy một lượt; chênh lệch nhỏ có thể do warmup, nhiệt độ, tải nền và nhiễu Windows. Không suy ra ý nghĩa thống kê từ một mẫu. Trace, checkpoint lớn và dữ liệu được giữ local, không đưa vào bài nộp. Raw JSON do benchmark sinh, không sửa tay.

Agreement so với reference FP32 trên **cùng weights của mỗi lượt**, không phải so dự đoán giữa các checkpoint train khác nhau. CUDA training chưa bật deterministic algorithms nên loss có thể lệch dù chỉ thay cách lấy scalar; không suy diễn mọi thay đổi inference ở tag sync_less là do giảm loss.item().

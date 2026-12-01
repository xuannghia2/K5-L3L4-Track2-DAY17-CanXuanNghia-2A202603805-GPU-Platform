# Báo cáo DAY17 — Cấn Xuân Nghĩa — 2A202603805

**Bản thực hành có AI hỗ trợ làm code, chạy lệnh và soạn phân tích/thiết kế theo yêu cầu của người dùng. Không mô tả đây là phần tự viết hoặc đã được học viên tự kiểm chứng. RULES.md giới hạn việc dùng AI; cần trao đổi với TA và tự thực hiện/giải thích trước khi dùng làm bài nộp cá nhân.**

## 1. Thông tin và môi trường

- Họ và tên: Cấn Xuân Nghĩa.
- MSSV: 2A202603805.
- Email: cannghia.xn@gmail.com.
- Lớp: L3L4.
- Track: Track 2.
- Buổi học: DAY17.
- Ngày học theo lịch LMS (ngày/tháng/năm): chưa được cung cấp.
- Repo: https://github.com/xuannghia2/K5-L3L4-Track2-Day17-CanXuanNghia-2A202603805-GPU-Platform
- S1/S2 chạy cùng máy Windows11, RTX3050 6GB, Python3.12.16, torch2.11.0+cu128.
- Nguồn số đo:S1 GPU thật local, S2 phép đo CPU/IO và mô phỏng của harness. Không dùng fixture S1, không sửa raw JSON.

## 2. Cách làm và bằng chứng

CP1:môi trường GPU/laptop, MSSV trước đo. CP2:baseline → profile → thay từng yếu tố → bench từng tag → export. CP3:dự đoán AI hỗ trợ commit`b35953e` trước matrix, giữ nguyên; code fix`ad19fd6`. CP4:shard6000 kiện và đối chiếu CPU/queue. CP5:thiết kế chatbot hỗ trợ, sizing/chi phí có giả định được ghi rõ.

- S1:[STACK](../../submission/s1/STACK.md), [OPTIMISE](../../submission/s1/OPTIMISE.md), [log trước thay đổi](../../submission/s1/EXPERIMENT_LOG.md), [export](../../results/s1.json), [raw runs](../../results/s1/).
- S2:[predictions](../../submission/s2/predictions.yaml), [FINDINGS](../../submission/s2/FINDINGS.md), [export](../../results/s2.json), [matrix](../../results/s2/matrix.json), [scaling](../../results/s2/scale_w1_processes.json), [shard](../../results/s2/shard.json), [CPU](../../results/s2/autoscale_cpu_sim.json), [queue](../../results/s2/autoscale_queue_sim.json).
- S3:[design YAML](../../submission/s3/design.yaml), [8 câu hỏi](../../submission/s3/DESIGN.md), [3 manifest](../../submission/s3/manifests/).

## 3. Quyết định kỹ thuật

Giữ start method spawn; hàm top-level thay lambda để pickle. Dùng semaphore cho bounded async và full parcel-ID + SHA256 cho shard. Queue policy tính starting worker trong tổng desired, giữ cửa sổ scale-down. S3 không đổi ResNet img/s thành LLM token/s: capacity chatbot là giả định0.5rps/replica, cần benchmark riêng. Ví dụ bảo vệ con số: ceil(2/(0.5×0.7))=6GPU; nếu X giảm một nửa thì cần12, vượt quota6.

## 4. Lỗi gặp và xử lý

Máy không có Python trong PATH nhưng đã có interpreter ở D:/VinAI/.tools; tạo venv riêng. Console cp1252 không in được dấu✓: dùng `python -X utf8`, không sửa bộ chấm. PyTorch CUDA được cài từ kho chính thức, driver có sẵn; không nhận bonus tự cài driver. Spawn starter có side effect lúc import và lambda không pickle được; đã sửa trong file được phép.

## 5. Tự đánh giá và giới hạn

Xem [score public](../../results/score_public.json) và [check log](../../submission/VALIDATION.txt) sau kiểm tra cuối. Điểm script là ước tính; không có điểm TA/vấn đáp, ngưỡng GPU chưa hiệu chuẩn theo rubric. Mỗi GPU tag đo1lượt nên chưa có khoảng tin cậy. Kubernetes và chatbot chưa triển khai, giá là giả định. Không làm bonus YOLOX/Ray/gloo. Học viên cần tự xác nhận thông tin, chạy lại/giải thích số liệu và đối chiếu phạm vi AI được TA chấp nhận.

## 6. Nguồn và AI

OpenAI Codex hỗ trợ toàn bộ quá trình: thiết lập, sửa code, phép đo thật qua harness, phân tích và soạn tài liệu. Không khẳng định các phân tích này do học viên tự viết. Nguồn chính là README/RULES/CHECKPOINTS/docs và starter của VinUni-AI20k. Dữ liệu CIFAR-10 qua torchvision. Nguồn Qwen config và vLLM Docker được liên kết trong DESIGN. Không gửi secret, không tự nộp LMS.

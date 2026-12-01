# Chatbot hỗ trợ khách hàng — thiết kế scale 100×

**Bản thiết kế có AI hỗ trợ. Chưa triển khai Kubernetes hoặc benchmark LLM.** Tất cả capacity chatbot và đơn giá bên dưới là giả định kế hoạch; không phải số đo, báo giá hoặc cam kết SLO. S1 đo ResNet-18, không thể đổi img/s sang token/s.

## 1. Ứng dụng và tải

Khách gửi câu hỏi → API xác thực/lọc tenant → truy xuất FAQ được duyệt → tạo prompt có trích dẫn → Qwen2.5-0.5B-Instruct → kiểm câu trả lời → stream cho khách hoặc chuyển nhân viên. Model nhỏ nhằm minh họa tài nguyên; chất lượng tiếng Việt và độ chính xác chính sách cần đánh giá riêng trước khi dùng thật.

Từ 1 người lên 100 người, giả định mỗi người hỏi một lượt/50s khi cao điểm: λ=2 rps. Peak/average=5 nên average=0.4 rps, 34,560 request/ngày. SLO p95 hoàn tất ≤10s với tối đa 128 token output, input≤1920; có thể thêm mục tiêu TTFT≤2s. Chưa có phép đo chứng minh SLO này. Nếu người dùng hỏi mỗi 10s thì λ=10 rps, cần ceil(10/(0.5×0.7))=29 GPU, vượt quota6; cần hạn chế tải hoặc thay thiết kế.

## 2. Nút thắt và bằng chứng

S1: 1678.91 img/s, cold 0.3926s ở ResNet trên RTX3050. Đây chỉ chứng minh compute/cold start cần đo riêng, không là capacity LLM. Cold LLM **giả định 60s**, bao gồm init/load; dùng cache model và prewarm để tránh tải weights lúc peak. Nếu kéo weights qua mạng lâu hơn 60s thì kế hoạch này cần thay.

S2: W1 process speedup 2.33×; W3 async 7.70×. Chọn async cho API chờ retrieval/model; CPU-heavy tiền xử lý dùng worker process. Queue p95 2.0s so CPU 189.0s ở mô phỏng. Không áp những latency này trực tiếp cho chatbot, chỉ dùng để giải thích chọn queue/concurrency thay CPU cho model server.

## 3. Sizing và VRAM

| Tầng | λ | X giả định / replica | ρ | ceil(λ/(Xρ)) | W giả định | L=λW | λ×cold |
|---|---:|---:|---:|---:|---:|---:|---:|
| API/retrieval | 2 | 2 rps | 0.7 | 2 | 0.2s | 0.4 | 10 request |
| LLM | 2 | 0.5 rps | 0.7 | 6 | 8s | 16 | 120 request |

Hai GPU warm tối thiểu, sáu ở peak; 6×4=24 slot in flight lớn hơn L=16. Little dùng **mean W giả định**, không nhầm với p95 SLO. Một model replica giả định xử lý 4 request đồng thời, mỗi request8s nên X=0.5rps. Phải benchmark context/output/batching đúng cấu hình để thay X, W và cold; ResNet không xác nhận giả định này. 120 request phát sinh trong cold không thể xếp hàng 60s mà giữ SLO10s, nên prewarm và admission control là bắt buộc; không nhận headroom này là lời hứa đủ capacity.

Theo config model: 24 layer, 2 KV head, head dimension=896/14=64. FP16 KV tại context2048, concurrency4: 2(K,V)×24×2×64×2048×2 byte×4 = 100,663,296 byte = **0.09375 GiB**. Weights khoảng0.5B×2byte≈1GB; thêm activations, CUDA graph, allocator/runtime và fragmentation, dự trù tổng3–5GiB, cần đo peak thật. Có GQA nên không dùng14 attention head cho KV. Bật dtype half, context2048, max4 sequence; giới hạn runtime GPU memory85%. Chọn GPU6GB cùng lớp local để minh họa, một GPU nguyên/replica, không MIG/time slicing; model latency không được đo trong bài này.

## 4. Kiến trúc và scale

```mermaid
flowchart LR
  U[Khách hàng] --> A[API / tenant filter / rate limit]
  A --> R[(FAQ index + cache)]
  A --> Q[Admission + bounded queue]
  Q --> G[LLM 2 đến 6 GPU replica]
  G --> A
  A --> H[Nhân viên khi thiếu căn cứ]
  P[Prometheus] --> K[KEDA queue + lịch prewarm]
  K --> G
```

API là Deployment2 replica, HPA CPU chỉ là backstop cho request processing; IO latency và inflight cần giám sát thêm. Model Deployment scale theo queue, giữ2 warm và lịch6 từ13:50–16:00. Queue threshold2 là điểm khởi đầu giả định, chưa hiệu chuẩn cho SLO; phải load-test và thay threshold/policy. Scale down ổn định120s. Không lấy CPU thấp làm bằng chứng GPU rảnh.

## 5. GPU và quota

Dedicated GPU nguyên tránh chia sẻ thiếu cô lập latency. Quota thiết kế tối đa6 serving GPU; rolling update maxSurge1 cần **GPU thứ7 tạm thời** hoặc cập nhật trong giờ thấp tải. Nếu cluster chỉ có6, đổi rollout sang không surge và đánh giá capacity còn5 trước khi chạy; không giả định scheduler cấp GPU vô hạn. Dành priority cho serving, batch job xếp queue riêng/Kueue trong thiết kế; manifest này chưa cài Kueue. Laptop chỉ có1 GPU, không thể chứng minh vận hành6 replica; cluster là hạ tầng giả định cần cung cấp riêng.

## 6. Manifest và phạm vi kiểm chứng

Ba file: [API](manifests/01-api.yaml), [model](manifests/02-model.yaml), [scale](manifests/03-scale.yaml). GPU request/limit là số nguyên1; startup/readiness /health chặn route trước model engine sẵn sàng. Cần xác minh semantics endpoint ở image được pin. **Manifest minh họa chưa deploy**: image API là placeholder chưa build; vLLM latest phải pin digest và kiểm driver; KEDA/Prometheus/metric labels, storage FAQ, network/auth cần cấu hình môi trường. Parse YAML và s3 checker không chứng minh manifest chạy được trên cluster.

## 7. Khi hệ thống hỏng

| Failure | Detect | Respond |
|---|---|---|
| Prompt dài vượt context hoặc hết KV | Token count, GPU OOM, queue age | input1920/output128; rút history; trả429 khi hết slot |
| FAQ cũ/sai chính sách | Version, citation coverage, audit mẫu | Index bản duyệt; invalidate cache; chuyển nhân viên |
| GPU mới chưa Ready lúc burst | Ready replicas, TTFT, queue age | prewarm; giữ2 warm; timeout10s, bounded retry jitter |
| Retrieval lẫn tenant | Audit quyền, kiểm thử chéo | Lọc tenant bắt buộc, fail closed; không log PII |

## 8. Chi phí và phương án rẻ hơn

Đơn giá **giả định** GPU$0.30/h, API$0.10/replica-h và FAQ/storage$1/day; chưa gồm thuế, egress, monitoring, nhân sự, GPU spare. Không là giá của nhà cung cấp. Min GPU-hours/day=2×24=48; nếu giữ peak cả ngày=6×24=144. Lịch có2h peak cộng10phút prewarm: 2×24+4×(2+1/6)=56.6667GPU-h/day. GPU$17.00+API$4.80+storage$1 = **$22.80/day**, hay **$0.6597/1.000 request** ở average0.4rps. Nếu queue autoscaling giữ thêm replica ngoài lịch, chi phí tăng; tích phân replica-hours thực tế mới là hóa đơn đúng.

Rẻ hơn: cache FAQ chuẩn và chỉ gọi LLM50% request, không cache dữ liệu cá nhân; GPU peak ceil(1/(0.5×0.7))=3 thay6, warm2 giữ nguyên, GPU giờ lịch=48+1×(2+1/6)=50.1667, tiết kiệm$1.95/day theo giả định. Đổi lại cache invalidation, câu trả lời kém linh hoạt và hit-rate50% chưa đo. Với cùng đơn giá GPU giả định, một API model ngoài chỉ rẻ hơn khi chi phí model/request thấp hơn $17/34560=$0.000492; so thêm chất lượng và privacy trước quyết định.

## Nguồn

- [Config Qwen chính thức](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct/blob/main/config.json): kích thước attention/KV, dùng cho công thức VRAM.
- [vLLM Docker](https://docs.vllm.ai/en/latest/deployment/docker/): cách phục vụ bằng image, chưa xác minh triển khai ở máy này.
- [S1](../../results/s1.json), [S2](../../results/s2.json): bằng chứng lab thực tế, khác capacity LLM giả định.

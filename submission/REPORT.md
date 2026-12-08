# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: Trần Thị Lý (MSSV 2A202603404), làm một mình · Máy: MacBook Apple M2, 8 lõi CPU, RAM 16 GB (bộ nhớ hợp nhất, GPU tích hợp, Metal), macOS 15.6.1 · Engine + phiên bản: llama.cpp b12977 (commit 1579b0254, bản build sẵn macOS arm64)
Model: Qwen3-8B (Q4_K_M, Q8_0) · Ngày đo: 08/12/2026

## Khuyến nghị

Dùng llama.cpp b12977 với **Qwen3-8B-Q4_K_M.gguf**, `-np 2`, prompt bố cục A (khối cố định ở đầu, giờ và câu hỏi ở cuối). Q4_K_M qua gate (mean KLD 0,0123 so với Q8_0, top-1 91,6 %, 24/30 task tiếng Việt, bằng Q8_0) và decode nhanh hơn Q8_0 1,73 lần (18,3 so với 10,6 t/s). Knee dưới SLO trên máy này rất thấp: **0,05 req/s** (khoảng 3 request mỗi phút) cho cả `-np 2` và `-np 4`, còn `-np 1` không đạt SLO ở mức nào đã đo, nên một laptop M2 chỉ đủ cho thử nghiệm, không đủ cho giờ cao điểm của cả đội tài xế.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-8B-Q4_K_M.gguf | `results/quant.json` |
| Số slot (-np) | 2 | `results/sweep.json` |
| Knee dưới SLO (req/s) | 0,05 (`-np 2` và `-np 4`; `-np 1` không có knee) | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | ghi và commit trước khi chạy `steps/4_sweep.py` |

## 1 · KV calculator

Công thức (`servekit/kv.py`): bytes/token = 2 (K và V) × số lớp × số KV head × head_dim × byte mỗi phần tử. Với f16: Qwen3-0.6B và 1.7B là 114 688 B/token (28 lớp, 8 KV head, head_dim 128), Qwen3-4B và 8B là 147 456 B/token (36 lớp), Qwen3-14B là 163 840 B/token (40 lớp) (`results/kv.json`). KV không phụ thuộc số tham số mà phụ thuộc hình dạng attention: 0.6B và 1.7B bằng nhau, 4B và 8B bằng nhau. Qwen3-8B dùng GQA (32 query head, 8 KV head) nên KV nhỏ đi 4 lần so với mỗi head có K/V riêng.

Đối chiếu với llama-server (Qwen3-8B-Q4_K_M, `-c 4096`, `-v`): f16 tính 576,00 MiB, server báo 576,0 MiB, lệch +0,00 %; q8_0 tính 306,00 MiB, server báo 306,0 MiB, lệch +0,00 %. q8_0 không đúng một nửa (288 MiB) vì mỗi khối 32 giá trị tốn 32 byte int8 cộng 2 byte scale f16, tức 1,0625 byte mỗi giá trị: 576 × 1,0625 / 2 = 306 MiB.

## 2 · Thứ tự prompt

Dự đoán trước khi đo: B chậm hơn A rất nhiều vì giờ đặt ở đầu làm prefix cache không khớp từ token đầu tiên, nên mỗi lượt phải prefill lại gần hết 3k token; `--cache-reuse 256` cứu được B vì server có thể dùng lại khối cố định phía sau.

Kết quả (`results/prompt_order.json`, Qwen3-8B Q4_K_M, `-np 1`, 20 lượt): TTFT trung vị A **419 ms** (cache_n 2990, chỉ tính lại 42 token), B **18415 ms** (cache_n 14, tính lại 3018 token), B với `--cache-reuse 256` **18468 ms** (cache_n 14). B chậm hơn A khoảng 44 lần; prefill của máy khoảng 3018 / 18,4 s ≈ 164 token/s. Lần chạy trước cho 421 / 18399 / 18252 ms, nên số đo ổn định. Dự đoán của em đúng nửa đầu, sai nửa sau: reuse 256 không cứu được B, cache_n vẫn 14 (chỉ phần mở đầu chat template trước chuỗi giờ). Trong llama.cpp b12977, vòng reuse chỉ bỏ qua token thừa trong cache, không bỏ qua token mới của prompt, nên một token giờ đã đổi ở đầu chặn mọi khớp phía sau. Thí nghiệm `--trim-demo` xác nhận điều ngược lại: khi prompt mới bỏ bớt một đoạn ghi chú ở đầu, reuse 256 lấy lại 3002 token từ cache và TTFT giảm từ khoảng 18,2 s xuống 492 ms, còn reuse 0 vẫn tính lại 3000 token. Bài học: đặt mọi phần thay đổi (giờ, câu hỏi) ở cuối prompt; reuse chỉ giúp khi prompt bị cắt bớt, không giúp khi chèn token mới.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (đã ghi trong `submission/gate.json` và commit trước khi đo): mean KLD ≤ 0,05 · trùng top-1 ≥ 90 % · mất tối đa 7 điểm trên 30 task tiếng Việt. Lý do: Qwen3-8B chịu nén tốt hơn 0.6B nên KLD và top-1 đặt chặt hơn ví dụ của GV; 1 câu (3,3 điểm) nằm trong nhiễu của tập 30 câu nên cho phép mất tối đa 2 câu.

Base logits: em không nhận được file `Qwen3-8B-base.kld` của GV, và laptop 16 GB không chạy được bản BF16, nên em tự tính base từ Q8_0 (`--base-model models/Qwen3-8B-Q8_0.gguf`, 8 chunk × 512 token). Cửa 1 vì vậy đo Q4_K_M so với Q8_0, không phải so với bản 16 bit; Q8_0 so với chính nó cho KLD 0 và 100 % là hiển nhiên.

| model | GiB | tg128 t/s (×5) | pp512 t/s (×5) | mean KLD | top-1 % | tiếng Việt | gate |
|---|---:|---:|---:|---:|---:|---:|---|
| Qwen3-8B-Q4_K_M | 4,68 | 18,3 ± 0,2 | 176 | 0,0123 | 91,6 | 24/30 | qua |
| Qwen3-8B-Q8_0 | 8,11 | 10,6 ± 0,3 | 196 | 0 (base) | 100 (base) | 24/30 | qua |

Q4_K_M qua cửa 1 (KLD 0,0123, thấp hơn ngưỡng khoảng 4 lần; top-1 91,6 %, chỉ dư 1,6 điểm) và cửa 3 (24/30, bằng Q8_0, mất 0 điểm). Cửa 2 (needle ở context dài) không đo. Quant tăng tốc **decode** 1,73 lần (18,3 so với 10,6 t/s): mỗi token sinh ra phải đọc toàn bộ trọng số, Q4 nhẹ hơn khoảng 42 % nên đọc ít hơn, vì pha decode bị giới hạn bởi băng thông bộ nhớ. Quant **không** tăng tốc **prefill**, còn hơi chậm hơn (176 so với 196 t/s), vì prefill xử lý nhiều token một lúc nên bị giới hạn bởi sức tính, và Q4 tốn thêm công giải nén trọng số.

![Quant ladder](../results/quant.svg)

## 4 · Knee

SLO ghi trước khi đo: TTFT p95 ≤ 2 s, ITL ≤ 100 ms. Dự đoán trước khi đo: `-np 2` cho knee cao nhất; `-np 4` không cao hơn vì với Qwen3-8B GPU của M2 có thể đã gần hết sức ở 2 slot, thêm slot chỉ làm mỗi bước decode chậm hơn.

Tải open-loop Poisson, 20 request mỗi mức, cùng một chuỗi đến (seed 22), prompt 3k token chung đã warm-up vào mọi slot, `--n-predict 32`, `-c = 4096 × -np`. Lần chạy đầu với rate tự chọn (0,224 … 1,346 req/s) vỡ SLO ngay ở mức thấp nhất cho mọi `-np`, vì một request Qwen3-8B chạy một mình mất 2,2–2,6 s; em chạy lại với `--rates 0.05 0.1 0.15 0.2 0.3`, và `results/sweep.json` là lần chạy thứ hai này.

| -np | 0,05 req/s: p95 TTFT / ITL p50 | 0,10 req/s | 0,15 req/s | knee | goodput max |
|---|---|---|---|---:|---:|
| 1 | 2,14 s / 60 ms | 2,78 s / 60 ms | 3,61 s / 62 ms | không có | 0,128 req/s |
| 2 | 0,68 s / 72 ms | 3,07 s / 73 ms | 8,30 s / 113 ms | **0,05** | 0,049 req/s |
| 4 | 0,70 s / 65 ms | 3,89 s / 88 ms | 8,80 s / 111 ms | **0,05** | 0,045 req/s |

`-np 1` không có knee: một request chiếm slot khoảng 2,2 s (TTFT 0,42 s cộng 32 token × ~60 ms), nên chỉ cần hai request đến gần nhau là request sau chờ gần 2 s, và p95 của 20 request đã vượt 2 s ngay ở 0,05 req/s (2,14 s). Thêm slot cắt được hàng chờ này: ở 0,05 req/s, `-np 2` và `-np 4` có p95 TTFT 0,68–0,70 s. Nhưng giá của việc thêm slot là ITL: ITL p50 tăng từ 60 ms (`-np 1`) lên 65–73 ms ở tải nhẹ, rồi 111–113 ms ở 0,15 req/s, vượt SLO 100 ms, vì GPU phải chia sức cho nhiều request decode cùng lúc. Từ 0,10 req/s, mọi cấu hình đều vượt TTFT 2 s. Knee của `-np 2` và `-np 4` bằng nhau ở độ phân giải đo này; em chọn `-np 2` vì cần ít KV hơn (`-c` 8192 so với 16384) mà knee và goodput không kém. Dự đoán "`-np 2` thắng" đúng về lựa chọn nhưng không phải vì `-np 2` có knee cao hơn: ở 8B, cả 2 và 4 slot đều chỉ chịu được 0,05 req/s. Goodput max của `-np 1` cao nhất (0,128 req/s) vì phần lớn request vẫn đạt SLO riêng lẻ khi ITL thấp, nhưng p95 TTFT không đạt nên không có knee.

![Knee](../results/sweep.svg)

## Giới hạn

- Base KLD là Q8_0 tự tính, không phải BF16 của GV: cửa 1 chỉ cho biết Q4_K_M lệch bao nhiêu so với Q8_0.
- p95 của 20 request là giá trị thứ 19, rất nhạy với vài request đến dồn: lần chạy đầu `-np 4` ở 0,224 req/s cho p95 0,92 s, còn lần hai ở 0,10 req/s cho 3,89 s. Knee 0,05 cần đo lại với nhiều request hơn và các mức giữa 0,05 và 0,10.
- Tải đo với `--n-predict 32` và prompt chung đã nằm trong cache; câu trả lời dài hơn hoặc prompt riêng từng request sẽ làm knee thấp hơn.
- Task tiếng Việt chỉ 30 câu (mỗi câu 3,3 điểm), tập văn bản KLD 8 chunk × 512 token; llama-bench lặp 5 lần.
- Đo trên một laptop M2 với llama.cpp b12977; máy nóng dần qua các lượt đo, và các lượt khác nhau có thể chạy ở trạng thái nhiệt khác nhau.
- Cửa 2 (needle ở context dài) không đo.
- `-np 2` và `-np 4` chỉ có 3 mức rate (script dừng khi p95 TTFT > 2,5 × SLO ở 0,15 req/s); không kịp chạy lại với nhiều mức hơn trước hạn nộp.

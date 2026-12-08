# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: [điền tên, 1–3 người] · Máy: [điền chip, RAM, GPU nếu có] · Engine + phiên bản: [điền, ví dụ llama.cpp b12977]
Model: [điền, ví dụ Qwen3-8B] · Ngày đo: [điền]

## Khuyến nghị

[điền 2–3 câu: dùng engine nào, bản quant nào, mấy slot (-np); throughput hoặc goodput tại knee dưới SLO; bản đó qua gate hay không.]

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | [điền tên file] | `results/quant.json` |
| Số slot (-np) | [điền] | `results/sweep.json` |
| Knee dưới SLO (req/s) | [điền] | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ [điền] s · ITL ≤ [điền] ms | |

## 1 · KV calculator

[điền: bytes/token của ba config, công thức đã dùng, và so sánh với số llama-server báo ở cùng -c. Lệch bao nhiêu, vì sao.]

## 2 · Thứ tự prompt

Dự đoán trước khi đo: B chậm hơn A rất nhiều vì giờ đặt ở đầu làm prefix cache không khớp từ token đầu tiên, nên mỗi lượt phải prefill lại gần hết 3k token; `--cache-reuse 256` cứu được B vì server có thể dùng lại khối cố định phía sau.

Kết quả (`results/prompt_order.json`, Qwen3-8B Q4_K_M, -np 1, 20 lượt): TTFT trung vị A 419 ms (cache_n 2990, chỉ tính lại 42 token), B 18 415 ms (cache_n 14, tính lại 3018 token), B với --cache-reuse 256 là 18 468 ms (cache_n 14). B chậm hơn A khoảng 44 lần; prefill của máy khoảng 3018 / 18,4 s ≈ 164 token/s. Lần chạy trước cho 421 / 18 399 / 18 252 ms, nên số đo ổn định. Dự đoán của em đúng nửa đầu, sai nửa sau: reuse 256 không cứu được B, cache_n vẫn 14 (chỉ phần mở đầu chat template trước chuỗi giờ). Trong llama.cpp b12977, vòng reuse chỉ bỏ qua token thừa trong cache, không bỏ qua token mới của prompt, nên một token giờ đã đổi ở đầu chặn mọi khớp phía sau. Thí nghiệm --trim-demo xác nhận điều ngược lại: khi prompt mới bỏ bớt một đoạn ghi chú ở đầu, reuse 256 lấy lại 3002 token từ cache và TTFT giảm từ khoảng 18,2 s xuống 492 ms, còn reuse 0 vẫn phải tính lại 3000 token. Bài học: đặt mọi phần thay đổi (giờ, câu hỏi) ở cuối prompt; reuse chỉ giúp khi prompt bị cắt bớt, không giúp khi chèn thêm token mới.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (đã ghi trong `submission/gate.json` trước khi đo): [điền ba ngưỡng và một câu lý do]

[điền: bảng kích thước, tg t/s ± độ lệch, pp t/s, mean KLD, same-top %, điểm tiếng Việt, qua/trượt gate. Quant tăng tốc pha nào, không tăng tốc pha nào?]

![Quant ladder](../results/quant.svg)

## 4 · Knee

[điền: p95 TTFT theo rate cho từng -np, knee của từng đường, đổi lại ITL thế nào khi thêm slot.]

![Knee](../results/sweep.svg)

## Giới hạn

[điền: điều gì có thể làm số của bạn sai hoặc không áp dụng được ở nơi khác: máy đang chạy app khác, số lần lặp, model nhỏ hơn đề, tập văn bản KLD nhỏ, task tiếng Việt chỉ 30 câu…]

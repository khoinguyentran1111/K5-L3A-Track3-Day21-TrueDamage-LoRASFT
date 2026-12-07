# LAB 21 · Báo cáo (1 trang)

Nhóm: TrueDamage (Nguyễn Trần Anh Khôi, Nguyễn Đức Minh) · Máy: train trên laptop NVIDIA RTX 3050 Laptop 4 GB (bf16); CP3/CP4: laptop Windows NVIDIA RTX 3050 Ti Laptop 4 GB (bf16, CP3) / CPU `llama.cpp` `b12977` (CP4) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-TrueDamage-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/drive/folders/1iHNsy13mOjyzrfX8GOCy9vHABjaqitSr (`n21-lora.zip`, SHA-256 `c53e694f…e5239d`) · GGUF: https://drive.google.com/drive/folders/1iHNsy13mOjyzrfX8GOCy9vHABjaqitSr (`n21-f16.gguf` SHA-256 `b8c2437f…87534`, `n21-Q8_0.gguf` SHA-256 `f3f03e92…9f073`, `n21-Q4_K_M.gguf` SHA-256 `fa730343…1390f`) · Công cụ AI đã dùng: Claude Code, Antigravity (đọc code, chạy lệnh, soạn nháp nhận xét; số liệu lấy từ `results/` và `train_meta.json`)

## 1 · Mask audit
Trên row A-0002 quyết định 3/4, chỉ 37/1194 token (3.1%) mang loss: đúng khối `<tool_call>…</tool_call><|im_end|>` của
quyết định cuối. System prompt, câu user, các quyết định trước và mọi `<tool_response>` bị loại, vì tool result là lời của
database chứ không phải của model; train lên nó là dạy model tự bịa observation. Prompt inference là prefix của text train
(True), còn render cả trajectory chỉ đúng prefix 1/4 lượt, nên phải tách mỗi quyết định thành một dòng.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, all-linear (q/k/v/o/gate/up/down), lr 2e-4 cosine (warmup 10), 1 epoch,
effective batch 8 (1 × 8 accumulation), bf16, seed 21; 10,092,544 tham số train / 606M (1.67%) · rows: 1040 (contract tool)
· thời gian: 35.3 phút (130 step, RTX 3050 Laptop 4 GB). Bằng chứng: `results/train_meta.json`, `results/train_log.txt`.

Dữ liệu: pool N19 1058 lượt → 782 sau lọc verdict PASS → 727 sau khử trùng → 1040 dòng tool-call (mỗi quyết định một
dòng), 1,118,648 token trong đó 34,400 (3.08%) mang loss. Tách theo `task_id`: mỗi contract 360 task train / 60 task dev,
`assert_no_leak` xác nhận không task dev nào vào train. Lệch duy nhất so với config chuẩn: GPU 4 GB bị OOM ở dòng dài nhất
(1428 token, logits 1428 × 152k vocab), nên nhóm thêm cờ `--trim-logits` chỉ tính logits từ token supervised đầu tiên;
mask và loss giữ nguyên (kiểm trên cùng batch: 0.86967 = 0.86967), bộ nhớ đỉnh còn 1.8 GB.

Loss đi từ 0.68 (step 5) xuống 0.018 ở step 30 rồi dao động 0.001–0.024 tới cuối (step 130: 0.0049). Loss gần 0 chỉ nói
model chép được định dạng `<tool_call>` theo schema trên chính các task train, vốn rất khuôn mẫu; nó không nói model có
áp đúng 5 luật vận hành trên task dev chưa thấy, cũng không nói gì về contract SQL. Vì vậy nhóm không chọn adapter theo
loss mà để bước 3 trả lời bằng pass^k trên dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14253 |
| adapted | zero | 0.95 | 3456 |
| regression: SQL | base → adapted | 0.15 → 0.38 | |

Kết luận: Adapter `n21-lora` thắng rõ rệt baseline mạnh nhất của base trên contract `tool` (60 task dev, k = 3): `pass^k` tăng từ 0.25 (`base-tool-few`, `pass^1` = 0.28) lên 0.95 (`adapted-tool-zero`, `pass^1` = 0.96), trong khi `base-tool-zero` chỉ đạt `pass^k` = 0.07 (`pass^1` = 0.10). Cả hai bên đều đạt `format` = 1.00, nhưng adapter không cần ví dụ few-shot nên giảm chi phí từ 14253 xuống còn 3456 tokens / solved (ít hơn 4.1×); phần lỗi còn lại của adapted chỉ là 7/180 lượt với cùng lý do `"số xe bị đổi trạng thái = 0, cần 1"`. Trên contract `sql` không được train (regression check, cùng prompt `few`), `adapted-sql-few` không bị tụt mà còn tăng từ 0.15 lên 0.3833 (0.38, delta +0.2333; `format` tăng từ 0.72 lên 0.99, tokens / solved giảm từ 1651 xuống 1164).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.97 |

Export sang GGUF và quantize xuống `Q8_0` / `Q4_K_M` không làm giảm `pass^k` trên 30 task dev đầu tiên của contract `tool` (đều giữ nguyên `pass^k` = 0.9667 ≈ 0.97 và `format` = 1.00; riêng `Q4_K_M` giảm nhẹ `pass^1` từ 0.9889 xuống 0.9778). Chat template Qwen3 được nhúng trực tiếp trong file GGUF (`template_in_gguf: true`, 4168 ký tự) và `llama-server` dùng đúng `enable_thinking=false` trên cùng tập `task_ids` (`same_task_ids: true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo còn một số giới hạn: CP3 chạy trên 60 task dev của mỗi contract và CP4 chỉ chạy lại trên 30 task dev đầu (`--limit 30`), nên sự khác biệt nhỏ (như `pass^1` ở `Q4_K_M`) có thể dao động theo cỡ mẫu; k = 3 ở temperature = 0.7 và chỉ thử một seed train (seed 21) với một cấu hình LoRA cố định (`r=16`, `α=32`, `--trim-logits`) nên chưa đo độ ổn định qua nhiều seed; dữ liệu và môi trường LogiX hoàn toàn synthetic với schema hẹp (6 tool, 5 luật); ngoài ra CP3 chấm bằng HF trên GPU (`bf16`) còn CP4 chấm qua `llama-server` trên CPU (`b12977`).

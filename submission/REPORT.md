# LAB 21 · Báo cáo (1 trang)

Nhóm: TrueDamage (Nguyễn Trần Anh Khôi, Nguyễn Đức Minh) · Máy: train trên laptop NVIDIA RTX 3050 Laptop 4 GB (bf16); CP3/CP4: [điền máy của Minh] · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-TrueDamage-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: https://drive.google.com/drive/folders/1iHNsy13mOjyzrfX8GOCy9vHABjaqitSr (`n21-lora.zip`, SHA-256 `c53e694f…e5239d`) · GGUF: [điền link GGUF sau CP4] · Công cụ AI đã dùng: Claude Code (đọc code, chạy lệnh, soạn nháp nhận xét; số liệu lấy từ `results/` và `train_meta.json`)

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

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]

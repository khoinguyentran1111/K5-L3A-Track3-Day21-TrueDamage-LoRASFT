# LAB 21 · Báo cáo (1 trang)

Nhóm: TrueDamage (Nguyễn Trần Anh Khôi, Nguyễn Đức Minh) · Máy: train trên laptop NVIDIA RTX 3050 Laptop 4 GB (bf16); CP3/CP4: [điền máy của Minh] · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-TrueDamage-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Claude Code (đọc code, chạy lệnh, soạn nháp nhận xét; số liệu lấy từ `results/` và `train_meta.json`)

## 1 · Mask audit
Trên row A-0002 quyết định 3/4, chỉ 37/1194 token (3.1%) mang loss: đúng khối `<tool_call>…</tool_call><|im_end|>` của
quyết định cuối. System prompt, câu user, các quyết định trước và mọi `<tool_response>` bị loại, vì tool result là lời của
database chứ không phải của model; train lên nó là dạy model tự bịa observation. Prompt inference là prefix của text train
(True), còn render cả trajectory chỉ đúng prefix 1/4 lượt, nên phải tách mỗi quyết định thành một dòng.

## 2 · Train
Config: [điền r, α, target modules, lr, epochs] · rows: [số] · thời gian: [số] phút.
[viết 1–2 câu: loss nói gì, và vì sao không dùng nó để kết luận]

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

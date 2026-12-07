# LAB 21 · Nhóm

Tên nhóm: TrueDamage · Lớp: L3A · Repo: `K5-L3A-Track3-Day21-TrueDamage-LoRASFT`
(https://github.com/khoinguyentran1111/K5-L3A-Track3-Day21-TrueDamage-LoRASFT)

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Nguyễn Trần Anh Khôi (trưởng nhóm) | 2A202603422 | CP1 mask audit · CP2 data + train LoRA · REPORT §1–2 · quản lý repo | Đã nộp |
| 2 | Nguyễn Đức Minh | 2A202603765 | CP3 base vs adapted + regression · CP4 export GGUF · REPORT §3–5 · `verify.py` | Đã nộp |

## Phân công

Đường đi: **LogiX** (dữ liệu và benchmark có sẵn), model `Qwen/Qwen3-0.6B`, train contract A (tool-call), đo regression trên contract B (SQL).

| Checkpoint | Người làm | Lệnh | Sản phẩm |
|---|---|---|---|
| CP1 · Mask audit | Khôi | `python steps/1_mask_audit.py` (+ `--mode everything` để so sánh) | `submission/mask_audit.md`, `results/mask_audit.json` |
| CP2 · Data + train | Khôi | `python steps/2_train.py --smoke` rồi `python steps/2_train.py` | `adapters/n21-lora/` (link trong REPORT), REPORT §1–2 |
| CP3 · So sánh | Minh | `python steps/3_compare.py --adapter adapters/n21-lora` | `results/base-*.json`, `results/adapted-*.json`, `results/compare.json`, `results/summary.md`, REPORT §3 |
| CP4 · Export | Minh | `python steps/4_export.py --adapter adapters/n21-lora --limit 30` | `results/export.json`, link GGUF, REPORT §4 |
| Kiểm tra cuối | Minh (Khôi review) | `python verify.py` | REPORT §5, không còn dòng `FAIL` |

Bàn giao giữa hai người: adapter đã ở https://drive.google.com/drive/folders/1iHNsy13mOjyzrfX8GOCy9vHABjaqitSr
(`n21-lora.zip`, 39.5 MB, SHA-256 `c53e694fa44ab26837c608142b660008c1c2fbead4e4d5eb5629668770e5239d`).
Zip chứa file ở gốc, nên giải nén **vào** thư mục `adapters/n21-lora/` (phải thấy `adapters/n21-lora/adapter_config.json`),
ví dụ PowerShell: `Expand-Archive n21-lora.zip -DestinationPath adapters/n21-lora`. Minh chạy CP3, CP4 trên đúng adapter này;
không đổi `--limit` giữa các run CP3. Sau CP4, upload GGUF lên cùng thư mục Drive và điền link GGUF vào đầu REPORT.

Ghi chú khi chạy trên Windows (đã gặp ở CP2):
- transformers 5.26 tự tải kernel `liger` từ Hub và đòi `triton` (không có trên Windows): đặt `USE_HUB_KERNELS=NO` trước khi chạy.
- GPU 4 GB bị OOM ở dòng dài (~1.4k token, vocab 152k): CP2 thêm cờ `--trim-logits` (chỉ tính logits từ token supervised
  đầu tiên, loss y hệt; đã kiểm 0.86967 = 0.86967). CP3 trên GPU nhỏ: giảm `--batch` (mặc định 16), ví dụ `--batch 4`.

# Cá nhân

## NguyenTranAnhKhoi-2A202603422

- Checkpoint đã làm: CP1, CP2
- Đã làm gì: Đổi tên repo theo mẫu nhóm và chia việc. Chạy mask audit trên A-0002 quyết định 3/4 (37/1194 token mang
  loss; mode `everything` là 1194/1194), viết nhận xét trong `submission/mask_audit.md`. Chạy smoke run (32 dòng, 1.5 phút)
  rồi train LoRA r=16 α=32 all-linear lr 2e-4 1 epoch trên 1040 dòng tool-call (35.3 phút, RTX 3050 4 GB); sửa OOM bằng cờ
  `--trim-logits` (cùng loss, đã kiểm), ghi config, số dòng, thời gian, loss vào REPORT §1–2 và `results/train_meta.json`.
- Bằng chứng: `submission/mask_audit.md`, `results/mask_audit.json`, `results/train_meta.json`, `results/train_log.txt`,
  thay đổi trong `labkit/train.py` và `steps/2_train.py`.
- Đóng góp: 50%

## NguyenDucMinh-2A202603765

- Checkpoint đã làm: CP3, CP4, kiểm tra cuối (`verify.py`)
- Đã làm gì: Chạy so sánh live trên RTX 3050 Ti Laptop 4 GB (`bf16`, `--batch 2`, `USE_HUB_KERNELS=NO`) giữa base (`zero`, `few`) và `adapted` (`zero`) trên cùng 60 task dev contract `tool` với k = 3 (`base-tool-few` pass^k 0.25 → `adapted-tool-zero` pass^k 0.95), kèm regression contract `sql` (`base-sql-few` 0.15 → `adapted-sql-few` 0.3833). Merge và export GGUF (`f16`, `Q8_0`, `Q4_K_M`) bằng `llama.cpp` `b12977` và chạy lại 30 task dev qua `llama-server` (cả 3 bản giữ nguyên pass^k 0.9667, chat template nằm trong GGUF). Điền REPORT §3–5 và chạy `verify.py` (0 FAIL).
- Bằng chứng: `results/base-tool-zero.json`, `results/base-tool-few.json`, `results/base-sql-few.json`, `results/adapted-tool-zero.json`, `results/adapted-sql-few.json`, `results/compare.json`, `results/summary.md`, `results/export.json`, `results/export-n21-*.json`, `submission/REPORT.md`.
- Đóng góp: 50%

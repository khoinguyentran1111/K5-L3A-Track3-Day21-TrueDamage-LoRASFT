# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Chạy trên row A-0002, quyết định 3/4 (pool sau lọc: 1058 lượt đọc → 782 PASS → 727 sau khử trùng).
Chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>{assign_vehicle …}</tool_call><|im_end|>` sinh ra sau
prompt inference; system prompt, câu của user, hai quyết định trước (`get_shipment`, `find_vehicles`) và cả hai
`<tool_response>` đều xám. Tool result bị loại vì đó là dữ liệu do database trả về, không phải thứ model được phép tự
viết: nếu tính loss lên nó, model học cách tự bịa observation (ví dụ tự "trả lời hộ" `find_vehicles` với một xe không có
thật) thay vì gọi tool và chờ kết quả. Với mode `everything` thì 1194/1194 token (100%) mang loss, tức là phần lớn gradient
dồn vào việc chép lại system prompt và schema tool dài ~3.5k ký tự cộng với tool result, còn tín hiệu cho quyết định thật
chỉ chiếm ~3%; mode `all-assistant` (106 token) thì supervise cả các lượt trước trong một ngữ cảnh khác lúc inference.
Kiểm tra render cả trajectory cho thấy chỉ 1/4 lượt có prompt inference là prefix đúng (template Qwen3 chỉ chèn
`<think>

</think>` vào lượt assistant cuối), nên cách "mỗi quyết định một dòng" là bắt buộc để prompt lúc inference
luôn là prefix của text lúc train (dòng này: True).

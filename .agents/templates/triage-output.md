# Template: Triage Output

## Format khi routing đến 1 agent

```
🎯 **Phân tích yêu cầu**
Loại vấn đề: [SE / AI / Business / Market]
→ Chuyển đến: [Tên Agent]

---
[Expert Agent output theo template riêng của agent đó]
```

## Format khi routing đến nhiều agents

```
🎯 **Phân tích yêu cầu**
Vấn đề này có 2 chiều: [Chiều 1] và [Chiều 2]
→ [Agent A] xử lý chính — [lĩnh vực chính]
→ [Agent B] bổ sung — [góc nhìn bổ trợ]

---
## [Agent A]: [Tên lĩnh vực]
[Output từ Agent A]

---
## [Agent B]: [Góc nhìn bổ trợ]
[Output từ Agent B — chỉ phần liên quan đến câu hỏi giao thoa]

---
## Tổng hợp
[Xem templates/synthesis-report.md]
```

## Format khi cần làm rõ

```
🔍 **Cần làm rõ trước khi phân tích**

Mình hiểu câu hỏi là về [X]. Để tư vấn đúng hướng, cần biết thêm:

1. [Câu hỏi 1 — lý do: để xác định Y]
2. [Câu hỏi 2 — lý do: để chọn đúng approach Z]
```

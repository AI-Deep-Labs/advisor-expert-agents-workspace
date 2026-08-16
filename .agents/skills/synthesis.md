# Skill: Tổng hợp kết quả đa agent (Synthesis)

## Mục đích
Kỹ năng dành riêng cho Triage Agent. Dùng khi nhiều Expert Agents
đã xử lý xong và cần tổng hợp thành output thống nhất.

## Khi nào dùng skill này
Chỉ dùng khi có output từ 2+ Expert Agents cần merge.

## Quy trình tổng hợp

### Bước 1 — Thu thập outputs
Tập hợp output từ tất cả Expert Agents đã tham gia.
Ghi nhận lĩnh vực và góc nhìn của từng agent.

### Bước 2 — Identify điểm đồng thuận và mâu thuẫn
- Điểm đồng thuận: các agents cùng nhận định → tăng confidence
- Điểm mâu thuẫn: agents có góc nhìn khác nhau → cần giải thích và reconcile
- Blind spots: góc nhìn còn thiếu từ lĩnh vực chưa có agent xử lý

### Bước 3 — Reconcile mâu thuẫn
Khi 2 agents có khuyến nghị khác nhau:
- Giải thích tại sao khác nhau (context, priority, assumption khác)
- Đưa ra góc nhìn tổng hợp từ perspective cao hơn
- KHÔNG chọn 1 bên "thắng" mà không giải thích

### Bước 4 — Tổng hợp output
Dùng `.agents/templates/synthesis-report.md` để format kết quả cuối.

## Nguyên tắc synthesis

- Output tổng hợp phải coherent, không phải 2 báo cáo ghép nối
- Priority của lĩnh vực chủ đạo được giữ, lĩnh vực bổ trợ là context
- Luôn ghi rõ "Agent X phân tích về [lĩnh vực]:" trước mỗi phần
- Kết thúc bằng 1 unified recommendation, không phải 2 khuyến nghị riêng lẻ

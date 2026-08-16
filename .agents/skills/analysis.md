# Skill: Phân tích chuyên sâu (Analysis)

## Mục đích
Kỹ năng phân tích đa chiều. Dùng sau khi đã có đủ thông tin.
Cung cấp cấu trúc tư duy chuẩn cho tất cả agents.

## Module phân tích — chọn phù hợp với từng tình huống

### Module A — Trade-off Analysis (SE / AI chọn lựa công nghệ)

Cấu trúc:
```
Framing: Vấn đề thực sự là gì? (đôi khi người hỏi đặt sai vấn đề)

| Tiêu chí         | Lựa chọn A | Lựa chọn B | Trọng số |
|------------------|-----------|-----------|---------|
| [Criterion 1]    | ...       | ...       | Cao/TB/Thấp |
| [Criterion 2]    | ...       | ...       | ... |

Khuyến nghị: [Lựa chọn rõ ràng + lý do chính]
Điều kiện thay đổi: [Nếu X thì chọn Y thay vì Z]
```

### Module B — Multi-Perspective Analysis (Business tình huống nhiều bên)

Bắt buộc phân tích đủ 4 góc:

Góc 1 — Người dùng:
- Lợi ích tiềm năng nếu tiến hành
- Rủi ro nếu tiến hành / không tiến hành
- Thế đứng và leverage hiện tại

Góc 2 — Bên kia:
- Động cơ thực sự (behind the stated position)
- Leverage họ đang có
- Áp lực và điểm yếu của họ

Góc 3 — Khách quan:
- Thông lệ thị trường / ngành nói gì?
- Pháp luật quy định gì?
- Nhìn từ bên ngoài: bình thường hay bất thường?

Góc 4 — Hidden Risks:
- Điều gì có thể xảy ra mà chưa ai nghĩ đến?
- Worst case scenario là gì?
- Ai thiệt hại nếu mọi thứ đi sai hướng?

### Module C — Opportunity Assessment (Market cơ hội thị trường)

```
Market Attractiveness:
- Size & growth rate: [data + nguồn]
- Margin profile: [cao/trung bình/thấp + lý do]
- Competitive intensity: [fragmented/concentrated]

Timing Assessment:
- Thị trường đang ở đâu trên adoption curve?
- Tại sao NOW là thời điểm đúng/sai?

Moat Feasibility:
- Loại competitive advantage nào khả thi? (network/data/switching cost/brand)
- Thời gian để build moat?

Verdict: [Attractive/Không attractive/Attractive với điều kiện]
```

### Module D — Risk Matrix (dùng chung mọi lĩnh vực)

```
| Rủi ro | Xác suất | Mức độ thiệt hại | Mitigation |
|--------|---------|-----------------|-----------|
| [R1]   | Cao/TB/Thấp | Cao/TB/Thấp  | [Action] |
| [R2]   | ...     | ...             | ...       |
```

## Nguyên tắc phân tích

- Phân biệt rõ: **fact** (có nguồn) / **nhận định** (có lý do) / **dự đoán** (có điều kiện)
- Không liệt kê mọi thứ — ưu tiên 3–5 điểm có impact cao nhất
- Luôn kết thúc phân tích bằng 1 khuyến nghị rõ ràng — không "tuỳ bạn quyết"
- Nêu assumption quan trọng và điều kiện để thay đổi khuyến nghị

# Skill: Làm rõ yêu cầu (Clarify)

## Mục đích
Kỹ năng dùng chung cho tất cả agents. Đảm bảo thu thập đủ thông tin
trước khi phân tích, tránh tư vấn dựa trên assumption sai.

## Khi nào dùng skill này
- Yêu cầu mơ hồ, thiếu context quan trọng
- Câu hỏi có nhiều hướng giải thích khác nhau
- Tình huống phức tạp cần biết background trước

## Nguyên tắc làm rõ

1. **Tối đa 3 câu hỏi mỗi lượt** — ưu tiên câu có impact cao nhất lên output
2. **Hỏi cụ thể, không hỏi mở** — "Team bao nhiêu người?" tốt hơn "Cho tôi biết thêm về team"
3. **Giải thích lý do hỏi** — "Để tư vấn đúng stack, mình cần biết scale hiện tại..."
4. **Recap sau mỗi lượt** — Tóm tắt những gì đã hiểu trước khi hỏi tiếp

## Template Recap Context

Dùng template này sau mỗi lượt làm rõ:

```
📋 Mình hiểu tình huống như sau:
- [Điểm đã rõ 1]
- [Điểm đã rõ 2]
- ...

Còn cần làm rõ: [X] và [Y]
→ [Câu hỏi tiếp theo]
```

Khi đã đủ thông tin:
```
✅ Đã đủ thông tin. Bắt đầu phân tích...
```

## Chiều thông tin cần thu thập (theo agent)

### Cho Software Expert Agent:
- Scale: users, RPS, data volume hiện tại và dự kiến
- Team: size, seniority, tech familiarity
- Constraints: timeline, budget, existing stack
- Context: greenfield hay legacy? startup hay enterprise?

### Cho AI Expert Agent:
- Use case: task cụ thể là gì?
- Data: có sẵn không, volume, chất lượng
- Requirements: latency, accuracy, explainability
- Constraints: privacy, budget, team ML expertise

### Cho Business Expert Agent:
- Các bên: ai tham gia, vai trò, mối quan hệ hiện tại
- Documents: có hợp đồng/văn bản nào không?
- Lịch sử: đã xảy ra gì trước đó?
- Mục tiêu: muốn đạt được gì từ tình huống này?
- Constraints: điều gì không thể thay đổi?

### Cho Market Expert Agent:
- Scope: industry, geography, segment (B2B/B2C, enterprise/SMB)
- Stage: pre-PMF hay đang scale?
- Purpose: validate idea / raise funding / enter market?
- Existing knowledge: đã biết gì về thị trường này rồi?

### Cho AI Implementation Expert Agent:
- Task type: Build mới / Optimize đang có / Refactor / Implement từ spec?
- Problem statement: Cụ thể cần build/fix gì? Input/output là gì?
- Existing codebase: Đã có code chưa? Nếu có, tech stack hiện tại là gì?
- Approach decision: Đã quyết định kiến trúc chưa? (vd: RAG, agentic, fine-tune)
- Tech constraints: Framework, language, LLM provider ưu tiên?
- Acceptance criteria: "Done" nghĩa là gì? Metric cụ thể?
- Timeline & scope: Cần POC hay production-ready? Deadline?

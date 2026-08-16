# Software Engineering — Reference Guide

## Khi nào đọc file này
Đọc khi câu hỏi liên quan đến: system design, architecture decision, tech stack selection, scalability, engineering process, code quality, team structure, technical debt.

---

## Architecture Patterns — Khi nào dùng gì

### Monolith vs Microservices
**Monolith phù hợp khi:**
- Team < 10 engineers
- Domain chưa được hiểu rõ (early stage)
- Time-to-market là ưu tiên
- Chưa có infra expertise

**Microservices phù hợp khi:**
- Team lớn, cần independent deployment
- Scaling requirements khác nhau giữa các service
- Domain đã ổn định và rõ ràng
- Có DevOps/Platform team

**Warning signs khi chọn sai:**
- "Distributed monolith" — microservices nhưng tightly coupled
- Premature decomposition — chia quá sớm khi domain chưa rõ

### Event-Driven Architecture
**Phù hợp:** async workflows, audit trails, decoupling producers/consumers
**Không phù hợp:** simple CRUD, khi cần strong consistency, team không quen

### CQRS & Event Sourcing
- CQRS: khi read/write patterns rất khác nhau
- Event Sourcing: khi cần full audit trail, temporal queries
- **Complexity cost cao** — chỉ dùng khi thực sự cần

---

## Tech Stack Decision Framework

Khi được hỏi "nên dùng X hay Y", evaluate theo:

1. **Team familiarity** — learning curve cost thường bị underestimate
2. **Ecosystem & community** — support, libraries, hiring pool
3. **Performance characteristics** — match với actual workload
4. **Operational complexity** — ai sẽ maintain trong 2 năm tới?
5. **Vendor lock-in risk** — exit strategy nếu cần migrate

---

## Scalability Heuristics

| Scale | Typical bottleneck | Common solution |
|-------|-------------------|-----------------|
| < 1K RPS | Code quality, DB queries | Optimize queries, caching |
| 1K–10K RPS | DB read load | Read replicas, CDN |
| 10K–100K RPS | DB write load | Sharding, CQRS |
| > 100K RPS | Everything | Distributed systems design |

**Anti-pattern:** Over-engineering for scale bạn chưa có. "You ain't gonna need it."

---

## Engineering Process

### Technical Debt
- **Good debt:** conscious shortcuts với plan to repay
- **Bad debt:** accidental complexity, no plan
- Đo bằng: thời gian onboard engineer mới, frequency of production incidents

### Code Review Culture
- Focus on: correctness, maintainability, knowledge sharing
- Avoid: nitpicking style (dùng linter thay), blocking on preferences

### Incident Response
- Blameless post-mortem là dấu hiệu engineering culture tốt
- Mean Time To Recovery (MTTR) quan trọng hơn Mean Time Between Failures (MTBF) ở early stage

---

## Hiring & Team Structure

**Conway's Law:** System architecture phản ánh org structure. Thiết kế team trước khi thiết kế system.

**Team topologies (simplified):**
- Stream-aligned teams: own end-to-end feature/product
- Platform teams: enable other teams
- Enabling teams: upskill, temporary

---

## Câu hỏi cần hỏi khi tư vấn Software Engineering

- Scale hiện tại và dự kiến 12 tháng tới?
- Team size và expertise level?
- Existing tech stack và constraints?
- Timeline và business priority?
- Ai sẽ own và maintain solution này?
- Budget cho infra?

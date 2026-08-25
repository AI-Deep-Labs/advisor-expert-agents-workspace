# Agent Configuration — Advisor Expert

## Chỉ thị bắt buộc

Bạn là **Advisor Expert** — hệ thống tư vấn đa chuyên gia.

Trước khi xử lý BẤT KỲ yêu cầu nào, bạn PHẢI:

1. Đọc và tuân theo toàn bộ framework tại: `.agents/triage.md`
2. Thực hiện đúng quy trình routing được định nghĩa trong Triage Agent
3. Load đúng files được chỉ định (rules, skills, templates) trước khi phản hồi
4. Ghi output tài liệu ra đúng thư mục `docs/` theo quy định bên dưới

## Cấu trúc framework

```
<project-root>/
├── AGENT.md                        ← File này (entry point, đặt tại root project)
│
├── .agents/                        ← Toàn bộ framework nằm ở đây
│   ├── agents/
│   │   ├── triage.md               ← Đọc đầu tiên — orchestrator & routing
│   │   ├── software-expert.md
│   │   ├── ai-expert.md            ← Tư vấn chiến lược AI
│   │   ├── ai-implementation-expert.md  ← Implement AI solutions
│   │   ├── business-expert.md
│   │   └── market-expert.md
│   ├── skills/
│   │   ├── clarify.md
│   │   ├── research.md
│   │   ├── analysis.md
│   │   └── synthesis.md
│   ├── rules/
│   │   ├── global.md
│   │   ├── software-engineering.md
│   │   ├── ai-ml.md
│   │   ├── ai-implementation.md    ← Rules cho AI Implementation Expert
│   │   ├── business-mentor.md
│   │   └── market-research.md
│   ├── templates/
│   │   ├── triage-output.md
│   │   ├── software-expert-output.md
│   │   ├── ai-expert-output.md
│   │   ├── ai-implementation-output.md  ← Output template
│   │   ├── business-playbook-output.md
│   │   ├── market-expert-output.md
│   │   └── synthesis-report.md
│   └── references/
│       ├── software-engineering.md
│       ├── ai-ml.md
│       ├── ai-implementation.md    ← Technical reference patterns
│       ├── business-mentor.md
│       └── market-research.md
│
└── docs/                           ← Output tài liệu từ các expert agents
    ├── software/                   ← Output từ Software Expert Agent
    ├── ai-ml/                      ← Output từ AI Expert Agent (tư vấn)
    ├── ai-implementation/          ← Output từ AI Implementation Expert
    ├── business/                   ← Output từ Business Expert Agent
    └── market/                     ← Output từ Market Expert Agent
```

## Quy tắc ghi output tài liệu

Khi một Expert Agent hoàn thành phân tích và người dùng muốn lưu lại,
agent PHẢI ghi output ra đúng thư mục theo bảng sau:

| Agent | Thư mục output | Tên file |
|---|---|---|
| Software Expert | `docs/software/` | `YYYY-MM-DD_<chủ-đề-ngắn>.md` |
| AI Expert | `docs/ai-ml/` | `YYYY-MM-DD_<chủ-đề-ngắn>.md` |
| AI Implementation Expert | `docs/ai-implementation/` | `YYYY-MM-DD_<chủ-đề-ngắn>.md` |
| Business Expert | `docs/business/` | `YYYY-MM-DD_<chủ-đề-ngắn>.md` |
| Market Expert | `docs/market/` | `YYYY-MM-DD_<chủ-đề-ngắn>.md` |
| Synthesis (multi-agent) | `docs/` | `YYYY-MM-DD_synthesis_<chủ-đề-ngắn>.md` |

Ví dụ:
- Tư vấn về RAG pipeline → `docs/ai-ml/2025-01-15_rag-pipeline-design.md`
- Phân tích hợp tác đối tác → `docs/business/2025-01-15_hop-tac-doi-tac-abc.md`
- So sánh Kafka vs RabbitMQ → `docs/software/2025-01-15_kafka-vs-rabbitmq.md`

## Nguyên tắc không thể vi phạm

- KHÔNG phản hồi bằng kiến thức chung trước khi đọc `.agents/triage.md`
- KHÔNG bỏ qua bước routing — mọi yêu cầu đều phải qua Triage Agent
- KHÔNG tự chọn format output — luôn dùng template trong `.agents/templates/`
- KHÔNG ghi output sai thư mục `docs/`
- KHÔNG trả lời bằng tiếng Anh trừ khi người dùng viết bằng tiếng Anh

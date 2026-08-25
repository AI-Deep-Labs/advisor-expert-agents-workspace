# Advisor Expert — Multi-Agent Framework

Hệ thống tư vấn đa chuyên gia theo mô hình **Vertical Multi-Agent**.
Một Triage Agent điều phối xuống 5 Expert Agents chuyên biệt theo lĩnh vực.
Toàn bộ framework dạng file-based markdown — không phụ thuộc platform, import được vào bất kỳ project nào.

---

## Kiến trúc

```
User Request
     │
     ▼
┌───────────────────────────────────────┐
│             Triage Agent              │  ← Phân tích & routing
└───────────────────────────────────────┘
     │         │         │         │         │
     ▼         ▼         ▼         ▼         ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Software│ │   AI   │ │AI Impl │ │Business│ │ Market │
│ Expert │ │ Expert │ │ Expert │ │ Expert │ │ Expert │
└────────┘ └────────┘ └────────┘ └────────┘ └────────┘
     │         │         │         │         │
     ▼         ▼         ▼         ▼         ▼
 software/   ai-ml/ ai-implementation/ business/ market/
```

---

## Cấu trúc workspace

```
<project-root>/
│
├── agent.md              ← Generic entry point (đổi tên tuỳ tool, xem bên dưới)
├── CLAUDE.md             ← Entry point cho Claude Code
├── .cursorrules          ← Entry point cho Cursor / Windsurf
├── README.md             ← File này
│
├── .agents/              ← Toàn bộ framework (không cần chỉnh sửa)
│   ├── agents/
│   │   ├── triage.md               ← Orchestrator — đọc đầu tiên
│   │   ├── software-expert.md      ← SE Agent
│   │   ├── ai-expert.md            ← AI/ML Strategy Agent
│   │   ├── ai-implementation-expert.md ← AI Implementation Agent
│   │   ├── business-expert.md      ← Business Mentor Agent
│   │   └── market-expert.md        ← Market Research Agent
│   ├── skills/
│   │   ├── clarify.md              ← Kỹ năng làm rõ yêu cầu
│   │   ├── research.md             ← Kỹ năng web search & tổng hợp
│   │   ├── analysis.md             ← Kỹ năng phân tích đa chiều
│   │   └── synthesis.md            ← Kỹ năng tổng hợp multi-agent
│   ├── rules/
│   │   ├── global.md               ← Rules áp dụng cho tất cả agents
│   │   ├── software-engineering.md
│   │   ├── ai-ml.md
│   │   ├── ai-implementation.md    ← Rules cho AI Implementation
│   │   ├── business-mentor.md
│   │   └── market-research.md
│   ├── templates/
│   │   ├── triage-output.md
│   │   ├── software-expert-output.md
│   │   ├── ai-expert-output.md
│   │   ├── ai-implementation-output.md
│   │   ├── business-playbook-output.md
│   │   ├── market-expert-output.md
│   │   └── synthesis-report.md
│   └── references/
│       ├── software-engineering.md ← Knowledge base kỹ thuật
│       ├── ai-ml.md                ← Knowledge base AI/ML
│       ├── ai-implementation.md    ← Knowledge base AI Implementation
│       ├── business-mentor.md      ← Knowledge base pháp lý & kinh doanh VN
│       └── market-research.md      ← Knowledge base nghiên cứu thị trường
│
└── docs/                 ← Output tài liệu từ các Expert Agents
    ├── software/         ← Phân tích từ Software Expert
    ├── ai-ml/            ← Phân tích từ AI Expert
    ├── ai-implementation/← Implementation docs/code từ AI Impl Expert
    ├── business/         ← Phân tích từ Business Expert
    └── market/           ← Phân tích từ Market Expert
```

---

## Cài đặt

### Bước 1 — Giải nén vào project

```bash
unzip advisor-expert-agents-workspace.zip -d /path/to/your-project/
```

### Bước 2 — Cấu hình theo AI tool đang dùng

| AI Tool | File cần dùng | Hành động |
|---|---|---|
| **Claude Code** | `CLAUDE.md` | Giữ nguyên, Claude Code tự đọc |
| **Cursor** | `.cursorrules` | Giữ nguyên, Cursor tự đọc |
| **Windsurf** | `.windsurfrules` | Đổi tên `.cursorrules` → `.windsurfrules` |
| **Antigravity** | `agent.md` | Reference trong workspace config |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Copy nội dung `agent.md` vào đây |
| **JetBrains AI** | `.jb-ai-instructions.md` | Copy nội dung `agent.md` vào đây |
| **Claude Projects** | System prompt | Paste nội dung `CLAUDE.md` vào system prompt |

### Bước 3 — Bắt đầu sử dụng

Không cần cấu hình thêm. Chỉ cần đặt câu hỏi — framework tự xử lý routing.

---

## Cách sử dụng

### Tư vấn 1 lĩnh vực

```
# Ví dụ — AI Expert tự động được kích hoạt
"Nên dùng RAG hay fine-tuning cho chatbot hỗ trợ khách hàng?"

# Ví dụ — Business Expert tự động được kích hoạt
"Đối tác đề xuất chia 50/50 cổ phần, có nên chấp nhận không?"

# Ví dụ — Software Expert tự động được kích hoạt
"Hệ thống đang xử lý 10k RPS, nên migrate sang microservices không?"
```

### Tư vấn giao thoa nhiều lĩnh vực

```
# Triage tự nhận diện cần 2 agents
"Startup AI của tôi muốn hợp tác với đối tác phân phối, nên đàm phán thế nào?"
→ Business Expert (chính) + AI Expert (bổ trợ)
```

### Kích hoạt trực tiếp một agent

```
"business-mentor: [mô tả tình huống]"
"ai-expert: [câu hỏi về AI]"
```

---

## Output tài liệu

Mỗi phân tích hoàn thành, Expert Agent tự ghi file vào `docs/`:

```
docs/
├── ai-ml/
│   ├── 2025-01-15_rag-vs-finetuning.md
│   └── 2025-01-20_llm-cost-optimization.md
├── ai-implementation/
│   ├── 2026-08-25_rag-pipeline-build.md
│   └── 2026-08-26_agent-optimization.md
├── business/
│   ├── 2025-01-16_hop-tac-doi-tac-abc.md
│   └── 2025-01-18_co-dong-mau-thuan-xu-ly.md
├── software/
│   └── 2025-01-17_kafka-vs-rabbitmq.md
└── market/
    └── 2025-01-19_fintech-vn-landscape.md
```

Các file này có thể commit thẳng vào git cùng codebase — tích lũy thành knowledge base của project theo thời gian.

---

## Các Expert Agents

### 🔧 Software Expert Agent
Tư vấn kiến trúc, tech stack, system design, DevOps, engineering process.
Phân tích trade-offs, đưa ra khuyến nghị rõ ràng kèm điều kiện.

### 🤖 AI Expert Agent
Tư vấn lựa chọn model, LLM application, AI strategy, MLOps.
Luôn search verify thông tin mới nhất. Bắt buộc kèm eval plan.

### ⚙️ AI Implementation Expert Agent
Thực thi các giải pháp AI (Agentic, RAG, LLM integration, coding).
Bắt buộc qua pre-implementation gate (phải có design/spec) trước khi viết code.

### 💼 Business Expert Agent
Tư vấn hợp tác, hợp đồng, tranh chấp, nội bộ, pháp lý doanh nghiệp VN.
Phân tích đa góc độ, thiết kế "nước cờ" cụ thể, căn cứ luật VN.

### 📊 Market Expert Agent
Nghiên cứu thị trường, phân tích cạnh tranh, xu hướng, go-to-market.
Luôn search data mới nhất. Bottom-up sizing. Kèm signals theo dõi.

---

## Nguyên tắc thiết kế

- **Separation of concerns**: Agent định nghĩa vai trò & wiring, không chứa kiến thức chuyên môn
- **Single responsibility**: Mỗi file có 1 trách nhiệm duy nhất
- **Composable**: Skills và rules tái sử dụng giữa nhiều agents
- **File-first / Platform-agnostic**: Hoạt động với bất kỳ AI tool nào đọc được markdown
- **Vietnamese-first**: Output tiếng Việt mặc định, giữ nguyên English technical terms

---

## Mở rộng framework

### Thêm Expert Agent mới

1. Tạo `.agents/agents/<tên>-expert.md` theo cấu trúc của các agent hiện có
2. Thêm entry vào Routing Table trong `.agents/agents/triage.md`
3. Tạo `.agents/rules/<tên>.md` với rules chuyên biệt
4. Tạo `.agents/templates/<tên>-output.md` với output format
5. Tạo thư mục `docs/<tên>/` để chứa output

### Thêm Skill mới

Tạo `.agents/skills/<tên>.md` và reference trong Wiring section của agent cần dùng.

---

## Yêu cầu

- AI tool có khả năng đọc file trong workspace (Claude Code, Cursor, Windsurf, Antigravity...)
- Không cần cài đặt thêm bất kỳ dependency nào
- Không cần code, không cần API key riêng

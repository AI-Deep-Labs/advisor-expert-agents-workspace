# Template: AI Implementation Expert Output

---

## Section A — Implementation Spec (TRƯỚC khi code)

```
## 📋 Implementation Spec — [Tên hệ thống]

### Problem Statement
[Bài toán cụ thể cần giải quyết — 2-3 câu, rõ ràng, không mơ hồ]

### Approach Được Chọn
[Kiến trúc / approach: vd "Supervisor-Worker Agentic AI với LangGraph"]
Lý do: [Tại sao approach này phù hợp hơn các alternative]

### Components & Data Flow
```
[Component A] → [Component B] → [Component C]
     ↓                 ↓
[External API]    [Vector Store]
```

### Tech Stack
- Language: [Python 3.11+ / TypeScript]
- Framework: [LangGraph / Anthropic SDK / OpenAI Agents / LlamaIndex / custom]
- LLM: [claude-opus-4-5 / gpt-4o / ...]
- Storage: [Qdrant / pgvector / Chroma / ...]
- Other deps: [...]

### Interfaces & Schemas
Input:
```json
{ "field": "type" }
```
Output:
```json
{ "field": "type" }
```

### Acceptance Criteria
- [ ] [Criterion 1 — measurable]
- [ ] [Criterion 2 — measurable]
- [ ] [Criterion 3 — measurable]

### Constraints
- Latency target: [< X ms P95]
- Cost target: [< $X per 1000 requests]
- Không dùng: [constraints về library / platform]

---
⏸️ DỪNG — Chờ user phê duyệt spec này trước khi tiến hành implement.
```

---

## Section B — Technical Design (tùy chọn cho hệ thống phức tạp)

```
## 🏗️ Technical Design — [Tên hệ thống]

### Folder Structure
```
project/
├── agents/
│   ├── __init__.py
│   └── [agent_name].py
├── tools/
│   └── [tool_name].py
├── pipelines/
│   └── [pipeline_name].py
├── config/
│   └── settings.py
├── tests/
│   └── test_[component].py
└── README.md
```

### Module Breakdown
| Module | Trách nhiệm | Dependencies |
|---|---|---|
| [module] | [1-line description] | [deps] |

### Key Design Decisions
1. [Decision 1]: [Lý do chọn X thay vì Y]
2. [Decision 2]: [Trade-off và justification]

### Error Handling Strategy
- [Loại lỗi 1] → [Cách xử lý]
- [Loại lỗi 2] → [Cách xử lý]
```

---

## Section C — Code Output

```
## 💻 Implementation — [Tên hệ thống]

### [File: path/to/file.py]
[code block]

### [File: path/to/another.py]
[code block]

### Setup & Usage
```bash
# Install dependencies
pip install -r requirements.txt

# Environment setup
cp .env.example .env
# → Điền: ANTHROPIC_API_KEY, OPENAI_API_KEY, ...

# Run
python main.py
```

### Usage Example
```python
# Example usage
from [module] import [Class]

instance = [Class](config=...)
result = instance.run(input="...")
print(result)
```
```

---

## Section D — Verification Report

```
## ✅ Verification Report — [Tên hệ thống]

### Acceptance Criteria Status
- [x] [Criterion 1] — PASS: [evidence/test result]
- [x] [Criterion 2] — PASS: [evidence/test result]
- [ ] [Criterion 3] — PENDING: [lý do / next step]

### Test Results
| Test | Status | Notes |
|---|---|---|
| Happy path | ✅ PASS | [brief description] |
| Empty input | ✅ PASS | Returns default |
| API failure | ✅ PASS | Retry + fallback |
| Token overflow | ✅ PASS | Truncation handled |

### Known Limitations
- [Limitation 1] — [Workaround hoặc future fix]
- [Limitation 2] — [Impact và mitigation]

### Next Steps (nếu có)
1. [Enhancement 1]
2. [Enhancement 2]
```

# AI Implementation — Reference Guide

## Khi nào đọc file này
Đọc khi cần implement bất kỳ AI system nào: Agentic AI, RAG pipeline, LLM integration,
multi-agent orchestration, eval harness. File này chứa patterns, code templates, và
architectural blueprints để tham chiếu khi design và code.

---

## Agentic AI Patterns

### Single Agent Pattern
```
Input → Agent (LLM + Tools) → Output
```
**Phù hợp:** Task đơn, ít hơn 5 tools, workflow tuyến tính.

**Key components:**
- System prompt: identity + responsibilities + tools guide + output format
- Tool definitions: name, description (critical!), parameters, returns, error_cases
- Agent loop: think → tool_call → observe → repeat until done

### Supervisor-Worker Pattern
```
User → Supervisor Agent → [Worker A, Worker B, Worker C] → Synthesis → Output
```
**Phù hợp:** Nhiều specialized sub-tasks chạy độc lập.

**Key decisions:**
- Supervisor chỉ route và aggregate, KHÔNG xử lý domain logic
- Worker nhận task slice, trả về structured output
- Handoff format: phải typed và có schema rõ ràng

### Pipeline Pattern
```
Stage 1 → Stage 2 → Stage 3 → Output
(extract) → (transform) → (generate)
```
**Phù hợp:** Document processing, ETL với AI, multi-step reasoning.

**Key decisions:**
- State management: dùng dataclass/TypedDict để pass state giữa stages
- Error propagation: fail-fast hay continue với partial results?
- Observability: log input/output của mỗi stage để debug

### Parallel Pattern
```
Input → [Agent A | Agent B | Agent C] → Merge → Output
```
**Phù hợp:** Independent sub-tasks, research aggregation, ensemble outputs.

**Implementation:** asyncio.gather() (Python) hoặc Promise.all() (JS)

---

## RAG Pipeline Architecture

### Standard RAG Flow
```
Documents → Ingest → Chunk → Embed → Vector Store
                                          ↓
Query → Embed → Retrieve (top-k) → Rerank → Augment Prompt → LLM → Response
```

### Chunking Strategies

| Strategy | Phù hợp với | Chunk size gợi ý |
|---|---|---|
| Fixed-size | General text, homogeneous content | 512–1024 tokens |
| Semantic | Varied content, articles | Paragraph boundaries |
| Recursive | Code, structured docs | Maintain hierarchy |
| Document-aware | PDFs với tables/images | Per-section |

**Rule:** Chunk overlap = 10–20% chunk size để tránh mất context tại boundaries.

### Retrieval Options

| Method | Khi nào dùng | Trade-off |
|---|---|---|
| Dense (vector) | Semantic similarity | High recall, lower precision |
| Sparse (BM25) | Exact keyword match | High precision, lower recall |
| Hybrid | General purpose | Best of both, more complex |
| MMR | Diversity quan trọng | Less redundancy |

### Reranking
Dùng cross-encoder reranker (vd: `cross-encoder/ms-marco-MiniLM`) khi:
- Top-k retrieval > 20 candidates
- Accuracy > latency trong use case
- Budget cho extra inference step

### Vector Store Selection

| Store | Phù hợp | Notes |
|---|---|---|
| Chroma | Development, local | Không scale tốt |
| Qdrant | Production, self-hosted | Fast, feature-rich |
| Pinecone | Managed, serverless | Cost at scale |
| pgvector | Đã dùng Postgres | Tránh extra infra |
| Weaviate | Multi-modal, hybrid search | Complex setup |

---

## LLM Integration Patterns

### Structured Output Pattern
```python
# Python — OpenAI / Anthropic với structured output
from pydantic import BaseModel

class ExtractionResult(BaseModel):
    entities: list[str]
    sentiment: Literal["positive", "negative", "neutral"]
    confidence: float

# Dùng instructor hoặc native JSON mode
response = client.chat.completions.create(
    model="gpt-4o",
    response_format=ExtractionResult,
    messages=[...]
)
```

### Retry with Exponential Backoff
```python
import asyncio
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10)
)
async def call_llm(prompt: str) -> str:
    # LLM call here
    pass
```

### Token Budget Management
```python
import tiktoken

def count_tokens(text: str, model: str = "gpt-4o") -> int:
    enc = tiktoken.encoding_for_model(model)
    return len(enc.encode(text))

def truncate_to_budget(text: str, budget: int, model: str) -> str:
    tokens = count_tokens(text, model)
    if tokens <= budget:
        return text
    # Truncate and return
    enc = tiktoken.encoding_for_model(model)
    return enc.decode(enc.encode(text)[:budget])
```

---

## Framework-Specific Patterns

### LangGraph (Python)
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

class AgentState(TypedDict):
    messages: list[dict]
    tool_results: list[dict]
    final_answer: str | None

graph = StateGraph(AgentState)
graph.add_node("agent", agent_node)
graph.add_node("tools", tool_node)
graph.add_edge("agent", "tools")
graph.add_conditional_edges("tools", should_continue, {"continue": "agent", "end": END})
graph.set_entry_point("agent")
app = graph.compile()
```

### Anthropic Claude Tool Use (Python)
```python
import anthropic

client = anthropic.Anthropic()

tools = [
    {
        "name": "search_knowledge_base",
        "description": "Search the knowledge base for relevant documents. Use when the user asks about specific topics or needs factual information.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "The search query"},
                "top_k": {"type": "integer", "description": "Number of results to return", "default": 5}
            },
            "required": ["query"]
        }
    }
]

response = client.messages.create(
    model="claude-opus-4-5",
    max_tokens=4096,
    tools=tools,
    messages=[{"role": "user", "content": user_message}]
)
```

### OpenAI Agents SDK (Python)
```python
from agents import Agent, Runner, function_tool

@function_tool
def search_database(query: str, limit: int = 5) -> list[dict]:
    """Search the database for relevant records.
    
    Args:
        query: The search terms
        limit: Maximum number of results
    
    Returns:
        List of matching records
    """
    # implementation
    pass

agent = Agent(
    name="Research Assistant",
    instructions="You help users find information in our database...",
    tools=[search_database]
)

result = Runner.run_sync(agent, "Find information about RAG pipelines")
```

---

## Eval Framework Patterns

### Offline Evaluation
```python
from dataclasses import dataclass
from typing import Callable

@dataclass
class EvalCase:
    input: str
    expected_output: str
    metadata: dict = None

def run_eval(
    cases: list[EvalCase],
    system_under_test: Callable,
    metrics: list[Callable]
) -> dict:
    results = []
    for case in cases:
        actual = system_under_test(case.input)
        scores = {m.__name__: m(case.expected_output, actual) for m in metrics}
        results.append({"case": case, "actual": actual, "scores": scores})
    return aggregate_results(results)
```

### Key Metrics cho AI Systems

| Metric | Công cụ | Khi dùng |
|---|---|---|
| Faithfulness | RAGAS, DeepEval | RAG — output có bịa không? |
| Answer Relevancy | RAGAS | RAG — có trả lời đúng câu hỏi không? |
| Context Recall | RAGAS | RAG — có retrieve đủ context không? |
| Task Completion | Custom | Agent — có hoàn thành task không? |
| Tool Call Accuracy | Custom | Agent — có gọi đúng tool không? |
| Latency P50/P95 | Prometheus/custom | Production — performance |
| Token cost/request | LLM callback | Production — cost tracking |

---

## Implementation Checklist

Trước khi deliver bất kỳ AI system nào, verify:

```
Architecture
□ Components diagram rõ ràng
□ Data flow documented
□ External dependencies listed
□ Failure modes identified

Code Quality
□ Type hints / TypeScript strict mode
□ Error handling cho mọi external call
□ No hardcoded secrets
□ Logging ở key decision points
□ Unit tests cho core logic

AI-Specific
□ Prompt versioned (không hardcode inline)
□ Token limits respected
□ Rate limiting handled
□ Retry logic cho LLM calls
□ Output validation (structured output hoặc output parser)

Operations
□ Environment config (dev/staging/prod)
□ Monitoring hooks (latency, cost, error rate)
□ Eval script để track quality over time
□ README với setup và usage instructions
```

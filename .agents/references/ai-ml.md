# AI & Machine Learning — Reference Guide

## Khi nào đọc file này
Đọc khi câu hỏi về: chọn AI model/framework, xây dựng AI product, LLM applications, MLOps, AI strategy, so sánh AI vendors, fine-tuning vs RAG vs prompt engineering.

---

## LLM Decision Framework

### Khi nào dùng gì

| Approach | Phù hợp khi | Chi phí | Complexity |
|----------|-------------|---------|------------|
| Prompt Engineering | Task đơn giản, cần nhanh | Thấp | Thấp |
| RAG | Cần domain knowledge cụ thể, data thay đổi thường xuyên | Trung bình | Trung bình |
| Fine-tuning | Cần style/format nhất quán, task rất specific | Cao | Cao |
| Pre-training | Research, cần full control | Rất cao | Rất cao |

**Nguyên tắc:** Thử Prompt Engineering trước. RAG nếu cần knowledge. Fine-tune chỉ khi hai cái trên không đủ.

### Model Selection (2024–2025 landscape)
- **Frontier models** (GPT-4o, Claude 3.x, Gemini 1.5): Tốt cho reasoning, complex tasks
- **Mid-tier** (GPT-4o-mini, Claude Haiku, Gemini Flash): Cost-effective cho production
- **Open source** (Llama 3, Mistral, Qwen): Control, privacy, no API cost — nhưng cần infra
- **Specialized** (Code: DeepSeek Coder; Vision: specialized VLMs): Task-specific performance

**Khi recommend model, luôn research latest benchmarks** — landscape thay đổi nhanh.

---

## AI Product Strategy

### Build vs Buy vs Partner
- **Buy (API):** Tốt cho MVP, không phải AI company, cần speed
- **Build:** Khi AI là core differentiator, cần control, scale justifies cost
- **Partner:** White-label, distribution play

### AI Product Risks
1. **Model dependency risk:** Vendor thay đổi pricing/API
2. **Data quality risk:** Garbage in, garbage out
3. **Hallucination risk:** Critical applications cần validation layer
4. **Latency risk:** User experience degradation
5. **Cost escalation:** Token costs ở scale không lường trước được

### Evaluation Framework cho AI Products
- **Offline eval:** Benchmark datasets, human eval
- **Online eval:** A/B test, user feedback signals
- **Safety eval:** Adversarial testing, red-teaming
- Đừng deploy without eval framework — impossible to improve what you can't measure

---

## MLOps Maturity Model

| Level | Characteristic |
|-------|---------------|
| 0 | Manual, ad-hoc, notebooks in production |
| 1 | Basic pipeline automation, version control |
| 2 | CI/CD for ML, automated retraining |
| 3 | Feature store, model registry, full observability |

**Khuyến nghị:** Hầu hết startups nên ở Level 1–2. Level 3 chỉ cần khi có dedicated ML platform team.

---

## AI Market Landscape (cần research để update)

**Key players by category:**
- **Foundation models:** OpenAI, Anthropic, Google, Meta (open), Mistral
- **AI infra:** AWS, GCP, Azure, CoreWeave (GPU cloud)
- **Vector DB:** Pinecone, Weaviate, Qdrant, pgvector (PostgreSQL)
- **LLM Ops:** LangSmith, Weights & Biases, Arize
- **AI App builders:** Vercel AI SDK, LlamaIndex, LangChain

**Trends cần theo dõi:**
- Multimodal capabilities expansion
- On-device AI (Apple, Qualcomm)
- Agentic AI frameworks
- AI coding assistants adoption
- Regulation landscape (EU AI Act)

---

## Câu hỏi cần hỏi khi tư vấn AI/ML

- Use case cụ thể là gì? (classification, generation, retrieval, etc.)
- Data hiện có như thế nào? (volume, quality, labels)
- Latency requirement? (real-time vs batch)
- Privacy/security constraints?
- Budget cho training và inference?
- Team có ML expertise không?
- Cần explainability không? (regulated industries)

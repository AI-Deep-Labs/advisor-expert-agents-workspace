# Release Notes - Advisor Expert Multi-Agent Framework v1.0.0

**Ngày phát hành:** 16/08/2026

## 🌟 Tổng quan
Phiên bản 1.0.0 chính thức phát hành **Advisor Expert**, hệ thống tư vấn đa chuyên gia theo mô hình **Vertical Multi-Agent**. Framework cung cấp giải pháp tư vấn toàn diện thông qua 4 Expert Agents chuyên biệt, được điều phối bởi 1 Triage Agent thông minh.

Toàn bộ framework được thiết kế hoàn toàn dựa trên các file markdown (file-based), không phụ thuộc vào nền tảng (platform-agnostic) và dễ dàng tích hợp vào bất kỳ dự án hoặc IDE nào.

## 🚀 Các tính năng nổi bật (Key Features)

### 1. Hệ thống Đa chuyên gia (Vertical Multi-Agent)
- **Triage Agent (Orchestrator):** Đóng vai trò làm Router, tiếp nhận yêu cầu, phân tích và tự động điều phối câu hỏi tới đúng Expert Agent hoặc gọi nhiều agent phối hợp khi có các câu hỏi đa lĩnh vực.
- **Software Expert Agent 🔧:** Tư vấn kiến trúc, tech stack, system design, DevOps và quy trình phần mềm.
- **AI/ML Expert Agent 🤖:** Tư vấn lựa chọn model, xây dựng LLM application, chiến lược AI và MLOps (luôn kèm eval plan).
- **Business Expert Agent 💼:** Mentor chiến lược kinh doanh, đàm phán hợp tác, tranh chấp, nội bộ và pháp lý doanh nghiệp tại Việt Nam.
- **Market Expert Agent 📊:** Chuyên gia nghiên cứu thị trường, phân tích đối thủ cạnh tranh, xu hướng, GTM và sizing thị trường.

### 2. Thiết kế linh hoạt & Tính module hóa cao
- Tách biệt rõ ràng thành các thành phần: **Agents** (vai trò), **Skills** (kỹ năng như clarify, research, analysis, synthesis), **Rules** (hướng dẫn cụ thể), và **Templates** (định dạng đầu ra).
- Các Knowledge Base kỹ thuật, nghiệp vụ được lưu trữ sẵn tại thư mục `references/`.

### 3. Chuẩn hóa Output & Quản lý tri thức dự án
- Tự động xuất báo cáo và tài liệu phân tích vào cấu trúc thư mục `docs/` trực quan: `docs/software/`, `docs/ai-ml/`, `docs/business/`, `docs/market/`.
- Lưu trữ tài liệu dưới dạng file Markdown với quy tắc đặt tên tự động (VD: `YYYY-MM-DD_<chủ-đề>.md`), giúp dự án dễ dàng version control và xây dựng knowledge base riêng biệt theo thời gian.

### 4. Tương thích Đa nền tảng (Platform Agnostic)
Hỗ trợ thiết lập "Zero-configuration" với hầu hết các AI Coding Assistants hiện tại (không cần API key hay cài dependency):
- **Claude Code** (qua `CLAUDE.md`)
- **Cursor** (qua `.cursorrules`)
- **Windsurf** (qua `.windsurfrules`)
- **Antigravity** (qua `agent.md`)
- **GitHub Copilot** (qua `.github/copilot-instructions.md`)
- **JetBrains AI** (qua `.jb-ai-instructions.md`)

## 🛠 Bắt đầu sử dụng
Đơn giản chỉ cần đưa các thư mục/file cấu hình vào gốc của workspace và tương tác với các AI Assistants bằng ngôn ngữ tự nhiên. Framework áp dụng nguyên tắc **Vietnamese-first**, tối ưu cho việc trao đổi chi tiết kỹ thuật bằng tiếng Việt nhưng vẫn giữ nguyên tính chính xác của thuật ngữ tiếng Anh.

---
*Hãy trải nghiệm sức mạnh tư vấn chuyên sâu cùng Advisor Expert Framework!*

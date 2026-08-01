# 🤖 SQL Agent RAG Chatbot — Hỏi đáp ngôn ngữ tự nhiên trên cơ sở dữ liệu SQL

Chatbot hiểu tiếng Việt tự nhiên, tự sinh và thực thi câu lệnh SQL trên SQLite, chạy trực tiếp trên Google Colab (không cần backend).

## Loại RAG: SQL Agent với RAG-grounding (không phải RAG trên văn bản)

Đây **không phải RAG cổ điển** (không truy xuất đoạn văn bản để đưa vào context). Thay vào đó là **Text-to-SQL Agent** được tăng cường bởi 2 cơ chế truy xuất kiểu RAG:

1. **Few-shot example selection bằng semantic search**: một tập câu hỏi mẫu → câu SQL mẫu được lưu dưới dạng vector (Chroma + OpenAI Embeddings). Khi có câu hỏi mới, hệ thống truy xuất ví dụ mẫu *gần nghĩa nhất* để đưa vào prompt (`SemanticSimilarityExampleSelector`), giúp agent sinh SQL chính xác hơn.
2. **Retriever tool cho proper nouns**: toàn bộ tên sản phẩm/danh mục thật trong DB được nhúng vector hóa. Khi cần lọc theo tên riêng (vd. tên sản phẩm), agent bắt buộc phải tra cứu qua tool `search_proper_nouns` trước — tránh việc agent "đoán mò" hoặc viết sai chính tả tên sản phẩm trong câu SQL.

Nói cách khác: RAG ở đây phục vụ việc **grounding cho SQL generation**, chứ không phải để trả lời trực tiếp từ đoạn văn bản truy xuất được.

## Công nghệ
- [LangChain](https://www.langchain.com/) SQL Agent (`create_sql_agent`, agent_type `openai-tools`)
- OpenAI GPT-4o-mini
- SQLite (`products.db`)
- ChromaDB (lưu vector cho few-shot examples + proper nouns)
- Gradio (giao diện chat)

## Danh sách file
| File | Mô tả |
|---|---|
| `sql_agent_rag_chatbot.ipynb` | Notebook chính: build agent, few-shot selector, retriever tool, giao diện Gradio |
| `generate_sample_database.ipynb` | Tạo `products.db` mẫu (bảng `products`, `categories`) từ dataset công khai trên Hugging Face |
| `products.db` | SQLite database mẫu |

## Chạy thử
Mở `sql_agent_rag_chatbot.ipynb` trên [Google Colab](https://colab.research.google.com/), chạy tuần tự các cell, nhập OpenAI API Key khi được hỏi.

## Giấy phép
Apache License 2.0 — xem `LICENSE`.

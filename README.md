# Ứng dụng LangChain Hỏi - Đáp Văn Bản (RAG với Llama & FAISS)
Dự án này minh họa cách xây dựng hệ thống hỏi - đáp (Question Answering) dựa trên nội dung văn bản tiếng Việt, sử dụng:
- LangChain để xử lý và tách văn bản thành các đoạn nhỏ (chunk).
- FAISS để lưu trữ và truy xuất vector embeddings.
- GPT4All Embeddings để mã hóa ngữ nghĩa văn bản.
- Llama (GGUF model) để sinh câu trả lời tự nhiên bằng tiếng Việt.
Hệ thống cho phép bạn nhập một đoạn văn bản bất kỳ, tạo cơ sở dữ liệu vector từ đó, và đặt câu hỏi để nhận câu trả lời chính xác dựa trên nội dung đã nhập.

## Công nghệ sử dụng
- LangChain
- FAISS
- GPT4AllEmbeddings
- PyPDF2
- tiktoken
- Hugging Face (Link: https://huggingface.co/vilm/vinallama-7b-chat-GGUF)

## Yêu cầu
- Python 3.x
- google.colab 

## Ưu điểm
- Hỗ trợ ngôn ngữ tiếng Việt hoàn toàn
- Chạy ngoại tuyến (offline) với mô hình GGUF
- Dễ mở rộng: hỗ trợ thêm PDF, website, nhiều văn bản
- Áp dụng cho chatbot doanh nghiệp, trợ lý tài liệu, ngân hàng, giáo dục, v.v.

## Mở rộng trong tương lai
- Tích hợp giao diện Streamlit / Gradio
- Hỗ trợ nạp dữ liệu từ file PDF / Word
- Sử dụng model embedding tốt hơn (e.g. sentence-transformers/all-MiniLM-L12-v2)
- Thêm chức năng tóm tắt và trích xuất thông tin 
Knowledge Assistant – RAG Application

Overview

Knowledge Assistant is an AI-powered document question-answering application built using Python, Streamlit, and Retrieval-Augmented Generation (RAG).

It allows users to upload documents and ask questions based on their content. The application retrieves relevant information from uploaded documents and generates answers with source references.

Features

- Upload PDF, DOCX, TXT, MD, CSV, JSON, and IPYNB files.
- Extract text from uploaded documents.
- Sentence-aware text chunking with overlap.
- Hybrid retrieval using semantic embeddings and TF-IDF keyword search.
- Reciprocal Rank Fusion for combining search results.
- AI-powered answers using Anthropic or OpenAI-compatible APIs.
- Extractive answering mode without an LLM.
- Streaming responses.
- Numbered source citations.
- Expandable source passages.
- Retrieval inspector to test document search.
- Document library management.
- Conversation history and Markdown export.
- Custom dark-themed Streamlit interface.

Technologies Used

- Python
- Streamlit
- NumPy
- Pandas
- Scikit-learn
- Sentence Transformers
- PyPDF
- Python-docx
- OpenAI API
- Anthropic API

Installation

Clone the repository:

git clone https://github.com/YOUR_USERNAME/knowledge-assistant-rag.git

Move into the project directory:

cd knowledge-assistant-rag

Install the required packages:

pip install streamlit pypdf python-docx scikit-learn numpy pandas anthropic openai

For semantic and hybrid retrieval:

pip install sentence-transformers

Run the Application

streamlit run rag_app.py

The application will open in your web browser.

How to Use

1. Open the Knowledge Assistant application.
2. Select an LLM provider from the sidebar.
3. Configure the required API key and model.
4. Open the Library section.
5. Upload your documents.
6. Wait until document processing is completed.
7. Go to the Chat section.
8. Ask questions about your uploaded documents.
9. View the generated answers and expand Sources to verify the information.

Supported LLM Providers

- Anthropic
- OpenAI-compatible APIs
- Extractive-only mode

Project Structure

knowledge-assistant-rag/
│
├── rag_app.py
├── README.md
└── requirements.txt

Important Note

The application uses Retrieval-Augmented Generation (RAG) to find relevant document passages. Answers are generated using the retrieved context.

Extractive-only mode does not require an API key.

API keys should be kept private and should never be committed to GitHub.

Future Improvements

- Full-document summarization.
- Support for larger document collections.
- Improved conversational memory.
- OCR support for scanned PDFs.
- More advanced document search.

License

This project is intended for educational and learning purposes.

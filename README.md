# CodeMate – AI Coding Assistant

CodeMate is an AI-powered coding assistant designed to help developers understand programming concepts, generate code, debug errors, and improve their coding skills.

Built using Google's Gemini API and Gradio, CodeMate combines conversational AI, Retrieval-Augmented Generation (RAG), and multimodal input to provide an interactive coding assistance experience.

## ✨ Features

- **AI-Powered Coding Assistance:** Generate code, debug errors, explain programming concepts, and suggest improvements.
- **RAG-Based Knowledge Retrieval:** Retrieve relevant information from uploaded programming documents using ChromaDB and sentence embeddings.
- **Conversational Memory:** Maintain conversation context to provide more relevant responses.
- **Multimodal Input:** Upload PDF documents and images for document analysis and coding assistance.
- **Streaming Responses:** Receive AI-generated responses progressively.
- **User Authentication:** Register and log in with password hashing using bcrypt.
- **Usage Analytics:** Track query counts, distinct users with logged queries, and average response time.
- **User-Specific History:** View recent interactions associated with the logged-in username.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| AI Model | Google Gemini |
| Interface | Gradio |
| RAG | ChromaDB |
| Embeddings | Sentence Transformers |
| PDF Processing | PyPDF |
| Image Processing | Pillow |
| Database | SQLite |
| Authentication | Bcrypt |
| Development Environment | Google Colab |

## 🏗️ Architecture

1. **User Authentication:** Users register or log in to access CodeMate.
2. **User Input:** Users submit coding questions or upload PDF and image files.
3. **Knowledge Retrieval:** Relevant document chunks are retrieved through semantic search using ChromaDB.
4. **AI Processing:** Google Gemini processes the prompt, conversation context, and relevant retrieved information.
5. **Response Generation:** CodeMate streams the generated response to the user.
6. **Analytics:** User queries and response times are recorded for usage tracking.

## 🚀 Getting Started

The current prototype was developed and tested in Google Colab.

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Install dependencies

```bash
pip install google-genai gradio python-dotenv pypdf chromadb sentence-transformers bcrypt pillow pandas
```

### 3. Configure Gemini API Key

Create a Gemini API key through Google AI Studio.

In Google Colab:

1. Open the Secrets panel.
2. Add a secret named `GEMINI_API_KEY`.
3. Enable notebook access to the secret.

### 4. Run the Notebook

Open the CodeMate notebook in Google Colab, execute the setup and application cells, and launch the Gradio interface.

## 🔐 Security

- Passwords are hashed using bcrypt.
- Parameterized SQL queries are used for database operations.
- Prompt-based safety guidelines help prevent unsafe coding assistance.
- API keys are stored using Colab Secrets rather than hardcoded in the notebook.

## 📊 Current Project Status

CodeMate currently runs as a functional prototype in Google Colab.

The following improvements are planned:

- Persistent database and vector storage.
- Stronger authentication and session management.
- More robust safety guardrails.
- Cloud deployment.
- Expanded documentation and testing.

## 🎯 Project Objective

The goal of CodeMate is to make programming assistance more accessible through an AI-powered platform that combines code generation, debugging, document-based knowledge retrieval, and conversational interaction.

## 👩‍💻 Author

**Lavanya R**

GitHub: [lav2024](https://github.com/lav2024)

---

*Developed as a Week 4 Major Project – Skill Nexis.*

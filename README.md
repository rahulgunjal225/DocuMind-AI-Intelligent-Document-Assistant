# 🧠 DocuMind AI – Intelligent Document Assistant

### AI-Powered Document Chat, Search & Summarization Platform

DocuMind AI is an intelligent document assistant that allows users to interact with PDF documents using AI. Users can upload documents, ask questions in natural language, extract relevant information, generate summaries, and analyze document content efficiently.

The application combines Django, Large Language Models (LLMs), semantic search, and document processing technologies to provide an interactive document intelligence experience.

---

## 🚀 Features

- **PDF Upload:** Upload and manage PDF documents.
- **AI Document Chat:** Ask questions and receive AI-generated answers based on document content.
- **Document Summarization:** Generate concise summaries of uploaded documents.
- **Semantic Search:** Find relevant information using intelligent search.
- **OCR Support:** Extract text from scanned documents.
- **Document Comparison:** Compare two PDF documents and identify differences.
- **Intelligent Information Extraction:** Retrieve useful insights from documents.
- **User Authentication:** Secure user account management.
- **Background Processing:** Handle document processing tasks asynchronously.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Django |
| AI / LLM | OpenAI API |
| Vector Database | Pinecone |
| Database | PostgreSQL |
| Task Queue | Celery |
| Message Broker / Cache | Redis |
| Frontend | HTML, CSS, JavaScript |
| Version Control | Git, GitHub |

---

## 🏗️ Project Architecture

```text
                 User
                   |
                   v
           Django Web Application
                   |
          ---------------------
          |                   |
          v                   v
     PDF Upload          User Authentication
          |
          v
     Document Processing
          |
      -------------
      |           |
      v           v
     OCR      Text Extraction
      |           |
      -------------
          |
          v
      Text Chunking
          |
          v
    Embedding Generation
          |
          v
    Pinecone Vector DB
          |
          v
    Semantic Retrieval
          |
          v
       OpenAI LLM
          |
          v
     AI-Generated Answer
          |
          v
        User
```

---

## 📂 Project Structure

```text
DocuMind-AI/
│
├── accounts/
├── chat/
├── core/
├── documents/
├── search/
├── teams/
│
├── static/
├── templates/
│
├── manage.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/rahulgunjal225/DocuMind-AI-Intelligent-Document-Assistant.git
```

### 2. Navigate to the Project Directory

```bash
cd DocuMind-AI-Intelligent-Document-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project root directory using `.env.example`.

Configure the required credentials:

```env
SECRET_KEY=your-django-secret-key
DEBUG=True

OPENAI_API_KEY=your-openai-api-key

PINECONE_API_KEY=your-pinecone-api-key
PINECONE_INDEX_NAME=your-pinecone-index
PINECONE_CLOUD=aws
PINECONE_REGION=us-east-1

DB_NAME=docchat
DB_USER=postgres
DB_PASSWORD=your-database-password
DB_HOST=localhost
DB_PORT=5432

REDIS_URL=your-redis-connection-url
```

Add any other variables required by the application, based on `.env.example`.

**Note:** Never share your API keys, passwords, or `.env` file publicly.

### 7. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 8. Create Superuser

```bash
python manage.py createsuperuser
```

### 9. Setup Pinecone Index

```bash
python manage.py setup_hybrid_index
```

### 10. Start Django Server

```bash
python manage.py runserver
```

Open your browser:

```text
http://127.0.0.1:8000/
```

### 11. Start Celery Worker

Open another terminal and run:

```bash
celery -A core worker --loglevel=info --pool=solo
```

Make sure Redis is configured and running before starting the worker.

---

## 🔑 Prerequisites

Before running the application, ensure you have:

- Python installed
- Git installed
- PostgreSQL database configured
- OpenAI API key
- Pinecone account and API key
- Redis connection
- Required environment variables configured

---

## 📸 Application Screenshots

Add your application screenshots to the `screenshots/` directory.

Once added, display them here:

```markdown
### Dashboard
![Dashboard](screenshots/dashboard.png)

### Document Upload
![Document Upload](screenshots/upload.png)

### AI Document Chat
![AI Chat](screenshots/chat.png)
```

---

## 🎯 Project Objective

The main objective of DocuMind AI is to simplify document analysis by allowing users to communicate with their documents through natural language.

It reduces manual document reading, improves information retrieval, and provides an intelligent way to understand large PDF documents.

---

## 🔮 Future Enhancements

- Support for DOCX, TXT, and additional document formats.
- Multilingual document conversations.
- Improved document analytics and visualization.
- Enhanced document recommendation system.
- Cloud deployment and scalability improvements.

---

## 👨‍💻 Developer

**Rahul Gunjal**

- GitHub: [@rahulgunjal225](https://github.com/rahulgunjal225)
- LinkedIn: [Rahul Gunjal](https://www.linkedin.com/in/rahul-gunjal-bb4657330/)

---


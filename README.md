# RAG App - Retrieval-Augmented Generation Application

A comprehensive Retrieval-Augmented Generation (RAG) application featuring a Django backend API and Streamlit frontend.

## Project Structure

```
rag-app/
├── backend/                    # Django API
│   ├── manage.py
│   ├── backend/               # Django project settings
│   │   ├── __init__.py
│   │   ├── settings.py
│   │   └── urls.py
│   └── rag/                   # RAG application
│       ├── models.py          # Database models
│       ├── views.py           # API views
│       ├── urls.py            # URL routing
│       └── services/          # Business logic
│           ├── rag_pipeline.py       # Main RAG orchestrator
│           ├── embeddings.py         # Embedding generation
│           ├── cache.py              # General caching
│           └── semantic_cache.py     # Semantic similarity cache
│
├── data/
│   └── documents.json         # Sample documents
│
├── ui/
│   └── streamlit_app.py       # Streamlit interface
│
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## Features

- **Semantic Search**: Find relevant documents using embeddings
- **Intelligent Caching**: Semantic cache for similar queries
- **REST API**: Full-featured Django REST framework API
- **Interactive UI**: Streamlit web interface
- **Document Management**: Store and retrieve documents

## Installation

1. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

### Backend (Django)

```bash
cd backend
python manage.py migrate
python manage.py runserver
```

The API will be available at `http://localhost:8000/api/rag/`

### Frontend (Streamlit)

```bash
streamlit run ui/streamlit_app.py
```

The UI will be available at `http://localhost:8501`

## API Endpoints

### Documents
- `GET /api/rag/documents/` - List all documents
- `POST /api/rag/documents/` - Create a new document
- `GET /api/rag/documents/{id}/` - Retrieve a specific document
- `PUT /api/rag/documents/{id}/` - Update a document
- `DELETE /api/rag/documents/{id}/` - Delete a document
- `POST /api/rag/documents/search/` - Search documents using RAG

### Queries
- `GET /api/rag/queries/` - List all queries
- `POST /api/rag/queries/` - Create a new query

## Configuration

### Backend Settings
Edit `backend/backend/settings.py`:
- `DEBUG`: Set to `False` in production
- `ALLOWED_HOSTS`: Add your domain
- `CORS_ALLOWED_ORIGINS`: Add frontend URL

### Environment Variables
Create a `.env` file in the project root:
```
DEBUG=True
DJANGO_SECRET_KEY=your-secret-key
EMBEDDING_MODEL=all-MiniLM-L6-v2
```

## Development

### Running Tests
```bash
cd backend
python manage.py test
```

### Database Migrations
```bash
cd backend
python manage.py makemigrations
python manage.py migrate
```

## Technologies

- **Backend**: Django 4.2, Django REST Framework
- **Frontend**: Streamlit
- **Embeddings**: Sentence Transformers
- **Similarity**: NumPy-based cosine similarity
- **Database**: SQLite (default)

## Future Enhancements

- [ ] Vector database integration (Pinecone, Weaviate)
- [ ] LLM integration for answer generation
- [ ] Advanced authentication
- [ ] Document upload and processing
- [ ] Query analytics and logging
- [ ] Batch operations
- [ ] WebSocket support for real-time queries

## License

MIT License

## Support

For issues and questions, please create an issue in the repository.

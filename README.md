# Meeting Effectiveness Analyzer - Minimal Scaffold

This scaffold provides a minimal FastAPI app and modules for:
- preprocessing transcripts
- computing participation stats
- detecting off-topic segments (fake FAISS for demo)
- extracting actions & decisions with simple heuristics

To run locally:
1. copy `.env.example` to `.env` and fill in Azure/OpenAI credentials if available
2. create a venv and install requirements: `pip install -r requirements.txt`
3. run the app: `uvicorn app.main:app --reload --port 8000`

Notes:
- This scaffold intentionally uses placeholder embeddings and simple heuristics so you can run it without cloud APIs.
- Replace `embed_text` and summarizer stubs with real Azure OpenAI calls and a FAISS index for production.

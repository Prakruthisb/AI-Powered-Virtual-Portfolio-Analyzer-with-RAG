# AI-Powered Virtual Portfolio Analyzer with RAG

A Streamlit app for tracking a virtual stock portfolio, with news sentiment analysis and an AI assistant that uses retrieval-augmented generation (RAG) over annual reports.

**Live demo:** https://ai-powered-virtual-portfolio-analyzer-with-rag.streamlit.app/

## Features
- Portfolio dashboard
- Financial metrics
- User login
- News sentiment analysis
- RAG over annual reports
- AI assistant

## Tech stack
| Area | Tools |
|---|---|
| App | Python 3.11, Streamlit |
| LLM | Groq (`llama-3.1-8b-instant`) |
| NLP and retrieval | FinBERT, Sentence Transformers, FAISS |
| Market data | yfinance, nse |
| Database | PostgreSQL, SQLAlchemy |

## Run locally
```bash
git clone https://github.com/Prakruthisb/AI-Powered-Virtual-Portfolio-Analyzer-with-RAG.git
cd ai-powered-virtual-portfolio-analyzer-with-rag
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:
```
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

JWT_SECRET=your_long_random_secret
COOKIE_PASSWORD=your_generated_secret
SENTIMENT_ENGINE=finbert

EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
DOC_MAX_REPORTS=3

LLM_PROVIDER=openai
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_API_KEY=your_groq_key
LLM_MODEL=openai/gpt-oss-20b

```

Start the app:
```bash
streamlit run app.py
```

## Deployment
Hosted on Streamlit Community Cloud. Add the same variables under the app's **Secrets** settings, using a hosted PostgreSQL URL.

## Disclaimer
This project is for educational purposes only and is not financial advice.
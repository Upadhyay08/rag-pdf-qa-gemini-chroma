# PDF Question Answering with RAG (Gemini + Chroma)

Ask questions about a PDF and get answers with source citations (file + page).
If the answer is not in the document, the system says "I don't know" and shows no sources.

## How it works
PDF -> chunks (500 chars) -> Gemini embeddings (3072-dim) -> Chroma (saved on disk)
Question -> top 2 similar chunks -> prompt + Gemini -> answer + citation

## Tech stack
Python, LangChain, Gemini (gemini-flash-latest, gemini-embedding-001), Chroma, PyPDFLoader

## Features
- Source citations (file name and page number)
- "I don't know" for questions outside the document
- Error handling so the app doesn't crash if the API fails
- Persistent vector store (Chroma)

## How to run
1. Open the notebook in Google Colab
2. Run the install cell, then restart the session
3. Add your Gemini API key when asked (never put the key in the code)
4. Upload a PDF and run the cells

## Future improvements
- Similarity score threshold
- Query transformation, fusion retrieval, reranking
- Evaluation with RAGAS

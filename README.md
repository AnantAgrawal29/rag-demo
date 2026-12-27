# RAG Demo | Tool-using LangGraph agent

An educational agent that routes questions to calculator tools or a searchable AI/ML knowledge base, then displays its answer and tool trace in Streamlit.

<p align="center">
  <img src="docs/readme-flow.svg" width="100%" alt="AGENT EXECUTION LOOP: QUESTION, Streamlit input → ROUTER, LangGraph / Groq → TOOLS, Math or FAISS → ANSWER, Result + trace"/>
</p>

![Python: 3.13+](https://img.shields.io/badge/Python-3.13%2B-3776AB?style=flat-square&logo=python&logoColor=white) ![LangGraph: Agent](https://img.shields.io/badge/LangGraph-Agent-493176?style=flat-square) ![FAISS: Vector search](https://img.shields.io/badge/FAISS-Vector%20search-30234B?style=flat-square) ![Streamlit: UI](https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

## What the demo implements

- Ingestion of local text documents into a FAISS index using Google Gemini embeddings.
- A LangGraph loop that calls Groq (`openai/gpt-oss-20b`), executes selected tools, then returns results to the model.
- Four tools: add, multiply, divide and search the knowledge base (top three retrieved chunks).
- Streamlit chat history and a sidebar that displays tool inputs and outputs for each turn.

## Start the demo

Requires Python 3.13+, uv, and Google and Groq API keys.

~~~bash
git clone https://github.com/AnantAgrawal29/rag-demo.git
cd rag-demo
uv sync
~~~

Copy [.env.example](.env.example) to `.env` and fill in `GOOGLE_API_KEY` and `GROQ_API_KEY`. Do not commit real keys.

~~~bash
uv run python ingest.py
uv run streamlit run app.py
~~~

Try asking *What is retrieval-augmented generation?* or *What is 12 × 7?* and inspect the tool trace.

> Rebuild the FAISS index from trusted sample documents. The current loader enables pickle deserialization; never load an index obtained from an untrusted source.

## Source map

| File | Purpose |
| --- | --- |
| [ingest.py](ingest.py) | Read text, chunk, embed and save the FAISS index |
| [agent.py](agent.py) | Tools, model binding and conditional LangGraph execution |
| [app.py](app.py) | Streamlit chat interface and trace viewer |
| [sample_docs/](sample_docs) | Sample AI/ML knowledge base |
| [experiments.ipynb](experiments.ipynb) | Additional experiments |

A learning prototype: responses are model-generated and not guaranteed to be correct; the displayed chat history is not passed back as full conversation context in the current agent invocation.

---

[Anant Agrawal · Portfolio](https://github.com/AnantAgrawal29)

# 🧠 Retrieval-Augmented Generation (RAG) with Google Gemini & LangGraph

This project is a fully working example of **Retrieval-Augmented Generation (RAG)** using **LangChain**, **LangGraph**, and **Google Gemini (gemini-2.5-flash)**. It combines document retrieval from external sources (PDFs or URLs) and large language model (LLM) reasoning for answering user queries based on real data.

---

## 📌 Features

- 🔗 Load documents from PDF or web URLs
- ✂️ Chunk documents into vectorized segments for semantic search
- 📥 Embed with `GoogleGenerativeAIEmbeddings`
- 🧠 Answer generation using `gemini-2.5-flash`
- 🔍 Tool-based vector similarity search (RAG)
- 🧩 Modular graph flow using `LangGraph`
- 💾 In-memory vector store for fast prototyping

---

## ⚙️ Setup

### 1. Install dependencies

```bash
pip install langchain langgraph langchain-google-genai langchain-community
pip install google-generativeai
```

### 2. Set environment variables

You will be prompted for these:

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=your_langsmith_key
export GOOGLE_API_KEY=your_google_api_key
```

Alternatively, they will be asked interactively via `getpass` in the script.

---

## 📄 How It Works

1. **Load documents** using `UnstructuredURLLoader` or `PyPDFLoader`
2. **Split content** into smaller chunks with `RecursiveCharacterTextSplitter`
3. **Embed chunks** with `GoogleGenerativeAIEmbeddings`
4. **Store vectors** in `InMemoryVectorStore`
5. **Set up tools** for retrieval and connect them via `LangGraph`
6. **Execute conversation flow**:
   - Check if a query needs retrieval
   - Perform similarity search
   - Generate answer using LLM based on retrieved content

---

## 🚀 Run the Graph

```python
input_message = "berikan kesimpulan dari projek ini"

for step in graph.stream(
    {"messages": [{"role": "user", "content": input_message}]},
    stream_mode="values",
    config={"configurable": {"thread_id": "abc123"}},
):
    step["messages"][-1].pretty_print()
```

---

## 📂 Example PDF Used

Replace with your own:

```python
docs = load_documents(pdf_paths=["25470-75676580933-3-PB.pdf"])
```

---

## ✅ Output Example

```
Source: {page_number: 1, source: "25470-...pdf"}
Content: "Latar belakang penelitian ini adalah ..."

Answer:
Penelitian ini bertujuan untuk ...
```

---

## 🧩 Tools & Models Used

- LangChain
- LangGraph
- GoogleGenerativeAI (Gemini)
- Python 3.9+

---

## 📜 License

MIT License
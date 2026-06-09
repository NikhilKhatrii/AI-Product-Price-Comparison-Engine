# Autonomous E-Commerce Price Comparison Agent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/17xIbAVj5jxC7wLFuNUtj3gkJQ6NzN7Os?usp=sharing)

An intelligent, multi-step AI agent built to autonomously discover, scrape, and compare real-time product pricing across major Indian e-commerce platforms. 

Instead of relying on basic LLM web-browsing, this agent utilizes a custom state-machine architecture and a local Retrieval-Augmented Generation (RAG) pipeline to navigate payload limits, bypass API crashes, and drastically reduce token consumption.

### 🚀 Key Features
* **Multi-Step Reasoning:** Identifies the core product, runs global searches, and dynamically patches missing major retailers (Amazon, Flipkart, Croma, Reliance) using fallback search tools.
* **Token-Optimized RAG Pipeline:** Downloads massive HTML payloads into local RAM and uses FAISS vector chunking to extract only the top 3 relevant pricing/stock sentences, preventing context-window overflow.
* **Live Execution Streaming:** Intercepts the LangGraph state continuously to stream the LLM's "thoughts" and tool-calls directly to the UI in real-time.
* **Precise Cost Tracking:** Accumulates and logs exact input/output token metrics across the entire cyclic run.

### 🛠️ Tech Stack
* **Framework:** LangGraph (to create AI Agent), LangChain
* **LLM:** Google Gemini 2.5 Flash
* **Vector Store & Embeddings:** FAISS, HuggingFace (`all-MiniLM-L6-v2`)
* **Tools:** Scrapling (Web Fetching), DuckDuckGo API (Search)

### 💻 How to Run
The easiest way to test this agent is directly in Google Colab.
1. Click the **Open in Colab** badge at the top of this page.
2. Add your `GOOGLE_API_KEY`.
3. Run all cells (`Runtime` > `Run all`).
4. Scroll to the bottom to drop in a product URL and watch the agent build your comparison matrix!

# 🤖 AI Research Pipeline

An intelligent multi-agent research assistant built with LangChain, LangGraph, Mistral AI, and Tavily Search. Given any topic, it automatically searches the web, scrapes top sources, writes a structured report, and critiques it — all in a clean Streamlit UI.

---

## 🚀 Features

- 🔍 **Search Agent** — Finds recent, reliable information using Tavily Search
- 📄 **Reader Agent** — Scrapes and extracts deep content from top URLs
- ✍️ **Writer Chain** — Generates a structured research report (Intro, Key Findings, Conclusion, Sources)
- 🧐 **Critic Chain** — Reviews and scores the report with strengths and areas to improve
- 🖥️ **Streamlit UI** — Clean, interactive interface to run the full pipeline

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| LLM | Mistral AI (`mistral-small-2506`) |
| Agents | LangGraph `create_react_agent` |
| Chains | LangChain LCEL (Runnables) |
| Web Search | Tavily API |
| Web Scraping | BeautifulSoup + Requests |
| UI | Streamlit |
| Env Management | python-dotenv |

---

## 📁 Project Structure
ai-research-pipeline/

├── app.py              # Streamlit UI

├── agents.py           # Search agent, Reader agent, Writer & Critic chains

├── pipeline.py         # Full 4-step pipeline orchestration

├── tools.py            # web_search and scrape_url tools

├── requirements.txt    # Dependencies

└── .gitignore          # Ignores .env and secrets

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/ai-research-pipeline.git
cd ai-research-pipeline
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

Create a `.env` file in the root directory:
MISTRAL_API_KEY=your_mistral_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here


---

## 🌐 Deployment (Streamlit Cloud)

Live Code : https://multi-agent-research-system-shnn9y9udy6jas3xswuedv.streamlit.app/  



## 🔄 Pipeline Flow

User Input (Topic)

│

▼

[Search Agent] ──► Tavily Search ──► Top 5 results with URLs & snippets

│

▼

[Reader Agent] ──► Scrapes top URL ──► Deep content extracted

│

▼

[Writer Chain] ──► Combines research ──► Structured report generated

│

▼

[Critic Chain] ──► Reviews report ──► Score + Strengths + Improvements

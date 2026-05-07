<div align="center">

# 🧠 AI Agents with Memory

### Build a Stateful Finance Advisor using the OpenAI Agents SDK

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![OpenAI](https://img.shields.io/badge/OpenAI-Agents_SDK-412991?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/openai/openai-agents-python)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![SQLite](https://img.shields.io/badge/SQLite-Memory_Backend-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)

*A hands-on notebook showing how to give an AI agent persistent memory using SQLiteSession — applied to a real-world personal finance use case.*

</div>

---

## 📖 About This Project

This project builds a **stateful Finance Advisor AI agent** using the OpenAI Agents SDK. The agent uses `SQLiteSession` to remember the entire conversation history across multiple turns — so it can reference what the user told it earlier when giving advice.

---

## 🗂️ Notebook Structure

| Section | What Happens |
|---------|--------------|
| **Environment Setup** | Install `openai-agents`, configure the OpenAI client, import `Agent`, `Runner`, `SQLiteSession` |
| **Define the Agent** | Create the Finance Advisor with a detailed system prompt covering expense tracking and budget advice |
| **Turn 1 — Log Expenses** | User tells the agent what they spent; agent logs it with category totals |
| **Turn 2 — Ask for Advice** | User asks for budget advice; agent recalls Turn 1 and responds with personalized, data-driven suggestions |

---

## 🤖 Agent: 💰 Finance Advisor

A conversational AI agent powered by GPT and backed by SQLite memory:

- Extracts spending data (amount, currency, category) from natural language
- Maintains a running total and per-category breakdown across the conversation
- When asked, recalls all prior messages and gives tailored budget advice
- Outputs concise Markdown summaries with key numbers and actionable suggestions

**How it works in the notebook:**

```
Turn 1
──────
You: I spent $120 on groceries, $40 on Uber, and $60 on restaurants this week.
🤖 Agent: Got it — recorded: $120 (groceries), $40 (transport), $60 (eating out).
          Running total: $220. Totals by category: groceries $120; transport $40; eating out $60.

Turn 2
──────
You: My weekly budget is $250. Based on everything I told you so far, where can I cut spending?
🤖 Agent: You're at $220 of your $250 budget — $30 remaining.
          Top categories: Groceries ($120) › Eating out ($60) › Transport ($40)
          Suggestions: [personalized advice based on Turn 1 data]
```

> The agent answers Turn 2 correctly **because** `SQLiteSession` preserved Turn 1 in memory.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `openai-agents==0.10.5` | Agent framework (`Agent`, `Runner`, `SQLiteSession`) |
| `SQLiteSession` | Persists full conversation history to a local `.sqlite` file |
| `GPT-4o-mini` | Language model powering the Finance Advisor |
| `Jupyter Notebook` | Interactive development environment |
| `python-dotenv` | Secure API key management via `.env` |

---

## 🚀 Quickstart

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2. (Optional) Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows
```

### 3. Install dependencies

```bash
pip install openai-agents==0.10.5 python-dotenv
```

### 4. Configure your API key

Create a `.env` file in the project root:

```bash
echo "OPENAI_API_KEY=your-api-key-here" > .env
```

Then in the notebook, replace the hardcoded key with:

```python
from dotenv import load_dotenv
import os

load_dotenv()
openai_api_key = os.getenv("OPENAI_API_KEY")
os.environ["OPENAI_API_KEY"] = openai_api_key
```

### 5. Launch the notebook

```bash
jupyter notebook "AI Agents with Memory.ipynb"
```

---

## 📁 Project Structure

```
📦 2_OpenAI_Agent_Financial_Assitance
 ┣ 📓 AI Agents with Memory.ipynb    ← Main notebook
 ┣ 📄 README.md                      ← You are here
 ┣ 📄 .gitignore                     ← Excludes .env, .sqlite, caches
 ┗ 🔒 .env                           ← NOT committed — your API key lives here
```

---

## 💡 Key Concepts

| Concept | Description |
|---------|-------------|
| **`SQLiteSession`** | Stores the full conversation in a local SQLite DB; injected into every `Runner.run()` call |
| **`Runner.run(session=...)`** | Async runner that passes memory context to the agent on each turn |
| **System Prompt** | Defines the agent's role, extraction rules, memory usage, and output format |
| **Multi-turn Dialogue** | The agent builds context progressively — Turn 2 depends on what was said in Turn 1 |

---

## ⚠️ Security Reminder

> Before pushing to GitHub, remove any hardcoded API key from the notebook.  
> Use `.env` + `python-dotenv` as shown above. The `.gitignore` already excludes `.env` and `.sqlite` files.

---

## 📚 References

- [OpenAI Agents SDK Docs](https://openai.github.io/openai-agents-python/)
- [OpenAI Platform](https://platform.openai.com/)
- Course material by [Dr. Ryan Ahmed](https://www.linkedin.com/in/dr-ryan-ahmed)

---

<div align="center">
Made for learning · Feel free to fork and extend 🚀
</div>

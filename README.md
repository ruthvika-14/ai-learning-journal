# 🤖 LeetCode for AI Agents

> A hands-on platform where you learn AI by **building and testing your own AI agents** through structured challenges — not by watching tutorials.

![Platform Preview](screenshots/preview.png)
<!-- Add your screenshot here later -->

---

## 🧠 What is this?

Most AI learning platforms are either too passive (watch videos) or too technical (read docs). **LeetCode for AI Agents** gives you a safe playground to learn by doing.

Instead of solving DSA problems, you:

1. 🎯 **Define** an AI agent's goal
2. ✍️ **Write** instructions (prompt engineering)
3. 📥 **Provide** structured inputs
4. 🚀 **Run** the agent
5. 📊 **Improve** based on the output

---

## ✨ Features

- 🧩 **Challenge Library** — Structured AI challenges with difficulty levels
- 🏋️ **Practice Mode** — Free sandbox to experiment with your own agents
- ⚡ **Live Agent Runner** — Run your agent and see output instantly
- 📝 **Submission Tracking** — All your attempts saved and tracked
- 🏆 **Leaderboard** *(coming soon)*
- 🔐 **Authentication** *(coming soon)*

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js (Client Components) |
| Backend | FastAPI |
| Database | SQLite |
| AI | Ollama + llama3 (local LLM) |
| Styling | Tailwind CSS |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- Node.js 18+
- [Ollama](https://ollama.com) installed locally

### 1. Clone the repo
```bash
git clone https://github.com/ruthvika-14/leetcode-for-ai-agents.git
cd leetcode-for-ai-agents
```

### 2. Set up the backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```
Backend runs at `http://127.0.0.1:8000`

### 3. Set up the frontend
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at `http://localhost:3000`

### 4. Pull the LLM model
```bash
ollama pull llama3
```

---

## 📁 Project Structure

```
leetcode-for-ai-agents/
├── backend/
│   ├── main.py          # FastAPI app + routes
│   ├── database.py      # SQLite connection
│   ├── models.py        # Pydantic models
│   └── requirements.txt
├── frontend/
│   ├── app/
│   │   ├── challenges/
│   │   │   └── [id]/    # Dynamic challenge pages
│   │   └── practice/    # AI sandbox
│   └── package.json
└── README.md
```

---

## 🗺 Roadmap

- [x] FastAPI backend with `/challenges` and `/practice/run` endpoints
- [x] Next.js frontend with challenge list + dynamic routes
- [x] End-to-end agent submission flow
- [ ] Real LLM integration (Ollama + llama3)
- [ ] Scoring & evaluation logic
- [ ] Pass/Fail feedback with explanation
- [ ] User authentication
- [ ] Leaderboard
- [ ] Cloud deployment

---

## 🙋‍♀️ Author

**Ruth** — M.S. Computer Science @ Cal State Sacramento  
[![GitHub](https://img.shields.io/badge/GitHub-ruthvika--14-181717?style=flat&logo=github)](https://github.com/ruthvika-14)

---

## 📄 License

MIT License — feel free to use and contribute!

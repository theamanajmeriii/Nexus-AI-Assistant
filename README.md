# Nexus AI Assistant

An autonomous AI assistant powered by Groq LLM with intelligent web search capabilities. The assistant decides when external information is required, retrieves real-time data using Tavily Search, maintains conversation memory, and delivers context-aware responses through a responsive web interface.

![Nexus AI Assistant](https://github.com/theamanajmeriii/Nexus-AI-Assistant/blob/8a73bc18887517d2d96421264822676c4c5e65e8/Ai%20chatbot/Screenshot%202026-06-26%20215518.png)

---

## Features

- Autonomous AI Agent
- Groq LLM Integration
- Intelligent Tool Calling
- Real-time Web Search (Tavily)
- Conversation Memory
- Multi-turn Conversations
- Responsive Chat UI
- Express.js Backend
- REST API Architecture
- Fast Response Generation

---

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js

### AI
- Groq SDK
- Llama 3.1 / Llama 3.3 Models

### Tools
- Tavily Search API
- Node Cache

---

## Project Structure

```
Nexus-AI-Assistant
│
├── frontend/
│   ├── index.html
│   └── app.js
│
├── chatbot.js
├── server.js
├── package.json
├── .env
└── README.md
```

---

## Environment Variables

Create a `.env` file.

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

---

## Installation

```bash
git clone https://github.com/theamanajmeriii/Nexus-AI-Assistant.git

cd Nexus-AI-Assistant

npm install
```

---

## Run

Start backend

```bash
node server.js
```

or

```bash
bun run server.js
```

Open

```
frontend/index.html
```

or serve it using VS Code Live Server.

---

## Example Questions

- Latest AI News
- Weather in Indore
- Who won the latest IPL match?
- Bitcoin price today
- Explain Quantum Computing
- Compare React vs Vue
- Latest OpenAI announcements

---

## Future Improvements

- Streaming Responses
- Markdown Rendering
- File Upload Support
- Voice Assistant
- Authentication
- Deployment
- Multi-Agent Workflow
- RAG Integration
- PDF Question Answering

---

## License

MIT License

---

## Author

**Aman Ajmeri**

GitHub: https://github.com/theamanajmeriii

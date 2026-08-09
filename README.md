# LangChain Gemini Chat Mentor with Memory

## 🚀 Project Overview

This project demonstrates how to build an AI mentor using **LangChain**, **Google Gemini**, and **Chat Memory**. The chatbot behaves like an experienced senior teacher and remembers previous messages within a session.

### Features

* Google Gemini Integration
* LangChain Expression Language (LCEL)
* Conversation Memory
* Session-based Chat History
* Interactive Command Line Chatbot
* Custom AI Personality (Senior Teacher)

---

## 📁 Project Structure

```
langchain-gemini-chat-memory/
│
├── app.py
├── .env
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🛠️ Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/langchain-gemini-chat-memory.git
cd langchain-gemini-chat-memory
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Create .env File

```env
GOOGLE_API_KEY=your_api_key_here
```

### 4. Run Project

```bash
python app.py
```

---

## 📦 requirements.txt

```txt
langchain
langchain-google-genai
python-dotenv
```

---

## 💡 How It Works

1. User sends a message.
2. Gemini receives the prompt.
3. Previous chat history is automatically added.
4. AI responds as a senior teacher.
5. Memory is stored using `InMemoryChatMessageHistory`.

---

## Example

```text
You: What is Python?

AI: Python is a beginner-friendly programming language...

You: Why should I learn it?

AI: Since we discussed Python earlier, it is useful because...
```

The chatbot remembers the previous conversation during the session.

---

## 🧠 Concepts Covered

* Prompt Engineering
* LangChain Chat Models
* Message History
* Session Management
* Google Gemini API
* Conversational AI

---

## 🔥 Future Improvements

* Streamlit Web Interface
* Multiple User Sessions
* FAISS-based Long-Term Memory
* RAG Integration
* Chat Export Feature

---

## Author

Sandeep Pilli

AI & ML Student | Learning Python, LangChain, and Generative AI

# 🤖 Agentic AI — 6-Day Hands-On Notebook Series

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Agents-1C3C3C)
![LangGraph](https://img.shields.io/badge/LangGraph-Workflows-FF6F61)
![Groq](https://img.shields.io/badge/Groq-LLM%20API-F55036)
![RAG](https://img.shields.io/badge/RAG-FAISS-005571)

A day-by-day, hands-on journey into **Agentic AI** — from my first LLM call to a LangGraph chatbot with tools. Every day builds on one running case study: **Sweet Crumbs Home Bakery**, an AI assistant for a home bakery.

## 📅 The Journey

| Day | Topic | What I Built |
|---|---|---|
| **Day 1** | First LLM calls with LangChain + Groq | System prompts, safe API-key handling, prompt-injection guard |
| **Day 2** | Python foundations + OpenAI SDK on Groq | Multi-turn terminal chatbot with conversation memory |
| **Day 3** | Prompt templates, chains & testing | LCEL chains, chat history, automated keyword test runner |
| **Day 4** | Tool-calling agents | Agent that checks prices/hours and saves orders to Google Sheets |
| **Day 5** | Memory & RAG | Ask questions about a PDF using embeddings + FAISS |
| **Day 6** | Workflows & LangGraph | Graph-based chatbot that decides when to call a Wikipedia tool |

## 🛠️ Tech Stack

Python · LangChain · LangGraph · Groq LLM API · OpenAI SDK · FAISS · Pydantic · Jupyter Notebooks

## 🧠 Key Concepts

- LLM calls, system prompts, and temperature
- Prompt templates and LCEL chains
- Tool calling with validated schemas (Pydantic)
- Retrieval-Augmented Generation (chunking → embeddings → vector search)
- Agent workflows as state graphs (nodes, tools, routing)

## ▶️ How to Explore

Open any day's folder and run its notebook top to bottom. Each folder has its own README explaining the concepts. You'll need a free [Groq API key](https://console.groq.com) stored as a Colab Secret or environment variable — never hard-coded.

---

By [Hannsika](https://github.com/hannsika99-arch) · Student at Aditya University · Learning Agentic AI, one day at a time 🚀

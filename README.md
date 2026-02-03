# LangChain Prompts Implementation

This repository focuses on **prompt engineering using LangChain**, covering how prompts are **structured, parameterized, reused, and controlled** in real applications.

The goal is to understand prompts as **first-class components** — not hardcoded strings — and build flexible, dynamic prompt systems.

---

## 📂 Project Overview

Langchain-prompts-implementation/
│
├── chatbot.py
├── chat_prompt_template.py
├── prompt_template.py
├── prompt_generator.py
├── message_placeholder.py
├── messages.py
├── temperature.py
├── prompt_ui.py
├── template.json
├── chat_history.txt

---

## 🧠 Concepts Covered

### 1. Prompt Templates
- Static and dynamic prompt templates
- Variable injection
- Reusable prompt patterns

**Files:**
- `prompt_template.py`
- `template.json`

---

### 2. Chat Prompt Templates
- System, human, and AI message roles
- Multi-turn prompt construction
- Structured chat prompts

**Files:**
- `chat_prompt_template.py`
- `messages.py`
- `message_placeholder.py`

---

### 3. Prompt Generation & Control
- Programmatic prompt creation
- Prompt composition
- Controlling randomness using temperature

**Files:**
- `prompt_generator.py`
- `temperature.py`

---

### 4. Prompt-Driven Chatbot
- Prompt-based conversation flow
- Chat history handling
- Context preservation

**Files:**
- `chatbot.py`
- `chat_history.txt`

---

### 5. Prompt UI (Experimental)
- Simple interface to generate and test prompts
- Prompt visualization and iteration

**File:**
- `prompt_ui.py`

---

## 🛠 Tech Stack
- Python
- LangChain
- JSON-based prompt templates
- LLM APIs (provider-agnostic)

---

## 🎯 Learning Objectives
- Treat prompts as structured, reusable components
- Understand chat message formatting in LangChain
- Learn how temperature affects LLM output
- Build maintainable prompt systems for GenAI apps

---

## ⚠️ Disclaimer
This repository is built for **learning and experimentation**, not production deployment.

---

## 👤 Author
**Rishabh Pawar**

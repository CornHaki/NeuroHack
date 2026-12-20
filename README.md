<div align="center">
  <img src="https://ui-avatars.com/api/?name=NM&background=0D1117&color=00FF00&size=120" alt="NeuroMemory Logo" width="120" height="120" style="border-radius: 20px;" />

  # 🧠 NeuroMemory
  **Infinite Context for AI Agents**

  *The cure for LLM amnesia. Real-time, long-term memory for 1,000+ turn conversations.*

  [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
  [![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](#)
  [![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](#)
  [![Groq](https://img.shields.io/badge/Groq_Llama_3-F55036?style=for-the-badge&logo=nvidia&logoColor=white)](#)
</div>

---

## 🚨 The Problem: "The Goldfish Effect"

Modern Large Language Models (LLMs) have a fatal architectural flaw: **Context Windows**.

* **Amnesia:** As a conversation scales past 100+ turns, early facts and user preferences are pushed out of the context window.
* **Latency:** Brute-forcing 50,000 tokens of history into a prompt for every single query creates massive processing delays.
* **Cost Inefficiency:** Re-processing identical historical tokens with every API call geometrically inflates operational costs.

**The Challenge:** How do you make an AI remember a user's name mentioned in Turn 1 while accurately answering a complex query in Turn 1,000—without crashing the system or spiking latency?

---

## 💡 The Solution: NeuroMemory Architecture

**NeuroMemory** is an intelligent, high-speed memory layer sitting between the user and the LLM. It acts as a hippocampal index for AI, decoupling "cognitive processing" (the LLM) from "information storage" (the Vector Database).

Instead of forcing the LLM to read the entire chat history, NeuroMemory dynamically curates the prompt:
1.  **Extracts:** Automatically identifies and extracts key facts in the background.
2.  **Embeds:** Converts facts into high-dimensional vectors via a lightweight, local model.
3.  **Retrieves:** Fetches *only* the precise memories relevant to the user's current query.
4.  **Injects:** Seamlessly injects this context into the LLM prompt at runtime.

### 🚀 Key Features

* **⚡ Zero-Latency Retrieval:** Utilizes local embeddings (`all-MiniLM-L6-v2`) and optimized cosine similarity to fetch exact memories in <200ms.
* **📚 Infinite Context Scaling:** Effectively scales to 1,000, 10,000, or 1M+ conversation turns without increasing the LLM prompt size or cost.
* **🧠 Self-Updating Intelligence:** The AI autonomously determines what is worth retaining (facts, logic, preferences) versus what to discard (noise, chitchat).
* **🛡️ Hackathon-Optimized:** Includes a custom "Time Travel" simulation script to instantly generate, test, and prove 1,000-turn recall capabilities.

---

## 🛠️ Tech Stack

| Component | Technology | Why we chose it |
| :--- | :--- | :--- |
| **LLM Engine** | **Groq (Llama-3.3-70B)** | Blazing fast inference (300+ tokens/s) for a seamless, real-time UX. |
| **Orchestration** | **LangChain** | Robust, industry-standard framework for chaining extraction and retrieval. |
| **Embeddings** | **HuggingFace (MiniLM)** | Local, privacy-first, and zero-cost vector generation. |
| **Frontend** | **Streamlit** | Rapid deployment of an interactive, clean UI for live demonstrations. |
| **Memory Store** | **JSON / Vector Hybrid** | Custom lightweight implementation prioritizing portability and retrieval speed. |

---

## 📸 System Architecture

```mermaid
graph TD
    A[User Query: 'What is my secret code?'] --> B(Embedding Engine)
    B --> C{Vector Search}
    C -->|Query Vector| D[(Memory Store - 1000 Items)]
    D -->|Top 3 Matches| E[Context Injection]
    E --> F[LLM Prompt Builder]
    F --> G[Groq / Llama 3]
    G --> H[Response: 'Your code is BlueMonkey99']
    
    classDef primary fill:#F55036,stroke:#fff,stroke-width:2px,color:#fff;
    classDef secondary fill:#1C3C3C,stroke:#fff,stroke-width:2px,color:#fff;
    class G primary;
    class B,C,D,E,F secondary;
```

---

## 🚀 Getting Started
Follow these steps to run the NeuroMemory environment locally.

Prerequisites:
- Python 3.10 or newer
- A Groq API Key
- The first run may download the MiniLM embedding model.

### Installation:
  1. **Clone the repository:**
  ```bash
  git clone https://github.com/CornHaki/NeuroHack.git
  cd NeuroHack
  ```
  2. **Create a virtual environment:**
  ```bash
  python -m venv venv
  source venv/bin/activate  # On Windows: venv\Scripts\activate
  ```
  3. **Install dependencies:**
  ```bash
  pip install -r memory_agent/requirements.txt
  ```
  4. **Environment Setup:** 
  Create a `memory_agent/.env` file in the root directory and add your Groq API key:
  ```bash
  GROQ_API_KEY=your_api_key_here
  ```
  5. **Run the Application:**
  ```bash
  streamlit run app.py
  ```

  ---

  ## 🧪 Running the "Time Travel" Simulation

  To test the infinite recall capabilities without typing 1,000 messages manually, run our simulation script:

  ```bash
  python simulate_memory.py --turns 1000
  ```

---

## 🎮 How to Test the Demo (Judges Guide)
Once the UI is running in your browser, follow these steps to verify functionality:
 #### 1. Verify Scale:
- Open the **Sidebar** (left panel).
- Click **"Refresh Memory View"**.
- Confirm that **1,000 stored vectors** are listed.  
  This indicates that the simulation executed successfully.
#### 2. Ask a "Turn 1" Question:
- Type: ```"What is my secret code?"```
- **Witness Retrieval:** The agent will ignore the 999 "distractor" memories and correctly retrieve the fact injected at Turn 1 (`BlueMonkey99`).
#### 3. Test New Memories:
- Type: ```"My favorite color is neon purple."```
#### 4. Test Recall:
- Ask: ```"What should I wear to the party?"```
- **Result:** The agent will suggest neon purple items, proving it combined old context with new context.
---

<div align="center">


<i>Built to make AI remember the things that matter.</i>
</div>

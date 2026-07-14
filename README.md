# 🔍 CodeTrace

> **Winner of Codegen's "Best Code Analysis Application" at Treehacks 2025 (Feb. 14-16)**  
> *Originally developed by Evan Ngo & Joshua Gomez-Marquez, rebranded and modernized as **CodeTrace**.*

CodeTrace is an interactive, AI-augmented call graph visualizer that helps developers understand complex Python codebases. By parsing Python code into Abstract Syntax Trees (AST), CodeTrace maps out every function definition and functional dependency, rendering them as a dynamic D3.js force-directed graph. 

Equipped with an integrated LLM chat interface and smart summary generator powered by Groq, CodeTrace turns code comprehension into a visual, conversational experience.

---

## 🚀 Key Features

*   **⚡ Dynamic AST Call Graph**: Automatically analyzes Python files in any directory to map functions (nodes) and call relationships (directed links).
*   **🎨 Rich D3.js Visualizations**: Drag, zoom, and pan around the code graph. Click any node to highlight all incoming and outgoing connections.
*   **🔴 Micro-Animations**: Visualizes runtime flow dynamically using animated path pulses along the directed dependency edges.
*   **💻 Movable Code Panels**: Click on any function node to pop up draggable, resizable code editor panels with live syntax highlighting (powered by Highlight.js).
*   **🔍 Smart Search & Filtering**: Autocomplete function-search helps you locate functions instantly in large graphs.
*   **🤖 AI Code Assistant (InsightAI)**: Chat directly with an LLM that has full context of your codebase graph structure. Ask questions like *"Which function handles user input?"* or *"Where does data caching happen?"*
*   **📝 Multi-Function Summarizer**: Highlight multiple functions and generate automated documentation of how they coordinate and work together.

---

## 🛠️ Architecture & Tech Stack

CodeTrace is built as a lightweight, performant, and clean multi-layered application:

*   **Frontend**: HTML5, Vanilla CSS, D3.js (v7) for graph rendering, Interact.js for window physics, and Highlight.js for code styling.
*   **Backend**: Flask (Python) exposing API endpoints (`/data` for graph, `/chatbot` for LLM, and `/summary` for grouping analysis).
*   **Code Parsing**: Built-in Python `ast` parser which safely traverses and resolves codebase structure without executing code.
*   **AI Engine**: Groq Python SDK powered by Llama 3.3 (70B) or Llama 3.1 (8B) models for ultra-low-latency code logic analysis.
*   **Desktop Wrapper**: Tkinter for folder selection integrated with `pywebview` to package it as a native desktop application.

---

## 📦 Installation & Setup

Get CodeTrace up and running on your machine in just a few steps:

### 1. Clone & Navigate
Navigate to the CodeTrace directory in your workspace or terminal:
```bash
cd CodeTrace
```

### 2. Setup a Virtual Environment
Create and activate a Python virtual environment:
```bash
# Create environment
python -m venv .venv

# Activate (Windows PowerShell)
.\.venv\Scripts\activate

# Activate (macOS/Linux)
source .venv/bin/activate
```

### 3. Install Dependencies
Install all required Python packages:
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the root of the project to add your Groq API key:
```env
GROQ_API_KEY=gsk_your_groq_api_key_goes_here
GROQ_MODEL=llama-3.3-70b-versatile  # Default, or use llama-3.1-8b-instant
```

---

## 🚦 How to Run CodeTrace

You can run CodeTrace in two different modes depending on your workflow:

### Mode A: Desktop Application Wrapper (Recommended)
This mode launches a Tkinter directory chooser and runs CodeTrace inside an embedded desktop webview window.
```bash
python main.py
```
*App will start locally on port `5001` and launch a native desktop GUI.*

### Mode B: Direct Web Server Execution
This mode starts the Flask server directly. It supports environment variable configurations, making it perfect for remote execution or custom port binding.
```bash
# Windows PowerShell
$env:PROJECT_DIR="C:\path\to\analyze"
$env:FLASK_PORT="5000"
python app.py

# macOS/Linux Bash
PROJECT_DIR="/path/to/analyze" FLASK_PORT="5000" python app.py
```
*If no `PROJECT_DIR` is provided, CodeTrace will gracefully fallback to analyzing its current directory.*

---

## 🔗 Links & References

*   **Original Devpost**: [CodeInsight Devpost](https://devpost.com/software/code-insight)
*   **LinkedIn**: [Evan Ngo](https://www.linkedin.com/in/evan-ngo/) | [Joshua Gomez-Marquez](https://www.linkedin.com/in/joshua-gm/)

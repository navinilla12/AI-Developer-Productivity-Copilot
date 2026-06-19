# 🚀 AI Developer Productivity Copilot

An AI-powered code intelligence system that analyzes Python code like a GitHub Copilot-style reviewer. It combines static analysis (AST, complexity metrics, bug detection) with an LLM-powered reasoning layer to generate intelligent code reviews, security insights, and refactoring suggestions.

---

## ✨ Features

### 🧠 Static Code Analysis
- AST-based parsing of Python code
- Function, class, and import extraction
- Cyclomatic complexity calculation
- Heuristic bug detection
- Code quality scoring system

### 🤖 LLM Intelligence Layer (Flan-T5)
- Human-like code explanations
- AI-powered code review
- Security vulnerability analysis
- Automated refactoring suggestions

### 📊 Visualization Engine
- Code quality score visualization
- Complexity distribution per function
- Bug detection summary charts

### 📁 Exportable Outputs
- JSON full analysis report
- CSV summary metrics
- Refactored code export
- Optional plot image exports (PNG)

---

## 🏗️ Project Architecture

Input Code → AST Analyzer → Static Metrics Engine → LLM Copilot Layer → Visualization Engine → Export (JSON/CSV/PNG)

---

## 📦 Installation

```bash
pip install transformers accelerate sentencepiece datasets
pip install fastapi uvicorn
pip install black autopep8 pylint
pip install rouge-score nltk
pip install pandas numpy scikit-learn
pip install huggingface_hub

"🚀 Usage"

sample_code = """
def divide(a, b):
    return a / b
"""

engine = AICopilotEngineV3(sample_code)

# Run analysis
result = engine.analyze()

# Generate visualizations
engine.visualize()

"📤 Export Reports"

save_report(result, "copilot_report.json")
save_summary(result, "copilot_summary.csv")

```
## 📊 Example Outputs
Code Quality Score (0–100)
Cyclomatic Complexity per function
Detected bugs & issues
AI-generated review comments
Security risk analysis

---
## 🔥 Tech Stack
Python
AST (Abstract Syntax Tree)
HuggingFace Transformers (Flan-T5)
Matplotlib
Pandas
Scikit-learn

---
## 🎯 Future Improvements
Streamlit dashboard UI
FastAPI backend for code review API
GitHub PR automation bot
VSCode extension integration
Fine-tuned LLM on HumanEval dataset

---
## 📌 Use Cases
AI-powered code review assistant
Developer productivity analytics
Secure coding assistant
Education & coding evaluation tools

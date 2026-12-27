# SmarTest — Dynamic AI Exam Generator & Evaluator

**SmarTest** is a modular web application designed to dynamically generate, solve, and evaluate Artificial Intelligence exam problems. Unlike traditional quiz platforms relying on static question banks, **answers are computed and verified in real time** through a high-performance **C++ computational core** bridged with a **Python (Streamlit)** web interface.

## Key Features & Question Modules

* **Search Strategy Benchmarking:** Dynamically executes and compares **Backtracking, BFS, A\*, and Hill Climbing** (measuring execution time and expanded nodes) on instances like *N-Queens* and *Knight's Tour* to determine the optimal strategy.
* **Constraint Satisfaction Problems (CSP):** Validates variable assignments (e.g., *Graph Coloring*) in real time using **Forward Checking** and **Minimum Remaining Values (MRV)** heuristics.
* **Game Theory (Normal Form):** Analyzes payoff matrices (e.g., *Prisoner's Dilemma*, *Stag Hunt*) to detect dominant strategies and **Nash Equilibria**.
* **Adversarial Search:** Executes recursive **Minimax with Alpha-Beta Pruning**, computing root values and tracking exact pruned leaf nodes to verify student answers.

## Architecture & Tech Stack

* **Frontend / Controller:** Python 3.12 + Streamlit (`app.py`)
* **Computational Core:** C++ (`data/cpp/`) invoked on demand via Python `subprocess`
* **Data & Evaluation:** Parameterized templates (`questions.json`) and automated attempt/score logging (`submissions.xlsx`)

## Team & Contributions

Developed collaboratively following an Agile methodology:

* **Víctor Carrillo (`@carrillitoo`) — Lead Architect & Frontend:** Streamlit UI (`app.py`), session state, and Python–C++ `subprocess` bridge.
* **Daniel Pérez (`@DaniPG22`) — Search Algorithms:** Search solvers (*Knight's Tour*, *N-Queens*), comparative logic (BFS, A\*, Hill Climbing), and C++ benchmarking.
* **Javier Peñalver — CSP & Logic:** Constraint graph solvers (*Graph Coloring*), Forward Checking, and MRV heuristics in C++.
* **Javier Sánchez — Game Theory & Data:** `questions.json` schema design, matrix parsing, and Nash Equilibrium detection.
* **Diego — Adversarial Search & QA:** Minimax with Alpha-Beta pruning in C++, Excel submission logging, and QA debugging.

---

## Installation & Setup

### Prerequisites
* **Python 3.9+**
* **C++ Compiler (`g++` / Clang):**
  * **Windows:** MinGW-w64 (ensure `g++` is in `PATH`)
  * **Linux (Ubuntu/Debian):** `sudo apt-get update && sudo apt-get install build-essential`
  * **macOS:** `xcode-select --install`

### 1. Create and Activate a Virtual Environment

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### 2. Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Application
```bash
streamlit run app.py
```
The web interface will open automatically at `http://localhost:8501`.
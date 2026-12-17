# 🎮 Connect 4 AI: Searching, Learning & Optimization

An Artificial Intelligence project that implements an intelligent Connect 4 player by combining classical search algorithms, machine learning, and optimization techniques.

Developed as part of the Artificial Intelligence (CSC 2105) course at the Egyptian Chinese University (ECU).

The project explores how search-based decision-making can be combined with a learned evaluation function to build an AI agent capable of playing Connect 4 strategically.

---

## 📌 Project Overview

The project integrates three main Artificial Intelligence concepts:

| Component | Implementation |
|---|---|
| Searching | Minimax with Depth Limiting |
| Search Optimization | Alpha-Beta Pruning |
| Learning | Linear Neuron trained on self-play data |
| Optimization | Batch Gradient Descent |

The AI evaluates board positions using three features:

- Center control.
- Three-in-a-row patterns.
- Two-in-a-row patterns.

The project compares manually selected evaluation weights against weights learned through training.

---

## 🧠 AI Techniques

### 1. Minimax Algorithm

Minimax is used to explore possible future moves and select the best action based on the opponent's optimal response.

A depth limit is applied to control the search space and computational cost.

### 2. Alpha-Beta Pruning

Alpha-Beta Pruning optimizes the Minimax search by eliminating branches that cannot influence the final decision.

It produces the same optimal result as Minimax while potentially exploring significantly fewer states.

### 3. Machine Learning

A linear neuron learns the weights of the board evaluation function using data generated from 300 self-play games.

The learned weights are then compared with manually defined weights.

### 4. Gradient Descent

Batch Gradient Descent is used to optimize the neuron's weights by minimizing the Mean Squared Error (MSE).

---

## ⚙️ Evaluation Function

The AI evaluates board positions using three main features:

| Feature | Description |
|---|---|
| Center | Rewards control of the center column |
| Threes | Evaluates three-in-a-row opportunities |
| Twos | Evaluates two-in-a-row opportunities |

The evaluation function combines these features using weighted values to estimate the strength of a board position.

---

## 📊 Model Training & Evaluation

The learning component uses 300 self-play games to generate training data.

The project compares:

- Hand-written evaluation weights.
- Machine-learning-based evaluation weights.

The comparison evaluates how learning can improve the AI's board evaluation strategy.

For detailed win, draw, and loss results, refer to Section 9 of the project notebook.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and experimentation |
| NumPy | Numerical computations |
| Matplotlib | Visualization |
| Tkinter | Graphical interface |

---

## 📂 Repository Structure

```text
Connect4-AI/
│
├── Connect4_AI_Project_Final.ipynb
│
├── index.html
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

---

## 🚀 Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/hagerhamddy/Connect4-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd Connect4-AI
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook Connect4_AI_Project_Final.ipynb
```

### 5. Run the Project

- Restart the notebook kernel.
- Run all cells from top to bottom.
- Allow the self-play experiments to finish.
- Run the final cell to launch the graphical interface.

**Note:** The Tkinter graphical interface runs locally and does not open directly in Google Colab.

---

## 📁 Project Files

| File | Description |
|---|---|
| `Connect4_AI_Project_Final.ipynb` | Complete project implementation |
| `requirements.txt` | Required Python libraries |
| `index.html` | HTML project file |
| `.gitignore` | Git ignored files configuration |

---

## 🎯 Learning Objectives

Through this project, we explored:

- Adversarial search and game-playing strategies.
- Minimax decision-making.
- Alpha-Beta Pruning.
- Feature-based board evaluation.
- Self-play data generation.
- Linear neuron training.
- Batch Gradient Descent.
- Comparing manually designed and learned evaluation functions.

---

## 🎓 Academic Information

**Course:** Artificial Intelligence (CSC 2105)

**University:** Egyptian Chinese University (ECU)

**Project:** Connect 4 AI – Searching, Learning & Optimization

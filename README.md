# Connect 4 AI: Searching, Learning, Optimization

Course project for Artificial Intelligence (CSC 2105), Egyptian Chinese University.

A Connect 4 player that combines the three required parts:

| Part | What we did |
|---|---|
| **Searching** | Minimax with a depth limit, plus Alpha-Beta pruning (same result, far fewer explored states) |
| **Learning** | A linear neuron learns the weights of the evaluation function from 300 self-play games |
| **Optimization** | Batch gradient descent minimizes the mean squared error of the neuron |

The evaluation function scores a board with three features (center, threes, twos). We compare a **hand-written** set of weights with the **learned** weights.

## Files

- `Connect4_AI_Project.ipynb`: the whole project (board, Minimax, Alpha-Beta, learning, comparison, console game and GUI).

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Connect4_AI_Project.ipynb
```

Run the cells from top to bottom (Restart, then Run All). Section 9 plays many games and takes a few minutes. The last cell opens the GUI window (`tkinter`, included with Python; it does not open in Google Colab).

## Results

See Section 9 of the notebook for the win/draw/loss table and the conclusion.

## Team

| # | Name | Part |
|---|---|---|
| 1 | | Game basics and console game (sections 0-3, 10) |
| 2 | | Hand evaluation (section 4) |
| 3 | | Minimax with depth limit (sections 5-6) |
| 4 | | Alpha-Beta pruning (bonus) |
| 5 | | Learning data (section 7) |
| 6 | | Neuron and gradient descent (section 8) |
| 7 | | Comparison and conclusion (section 9) |

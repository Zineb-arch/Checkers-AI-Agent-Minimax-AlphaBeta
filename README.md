#  Checkers AI Agent (Minimax, Alpha-Beta, Move Ordering)

An intelligent Checkers-playing agent implemented in Python using classical Artificial Intelligence search algorithms.  
The system allows a human player to compete against an AI agent that makes decisions using Minimax, Alpha-Beta Pruning, and Alpha-Beta with node ordering under time and depth constraints.

---

##  Overview

This project models Checkers as an adversarial search problem and implements a rational AI agent capable of selecting optimal moves.  
It demonstrates how search algorithms behave in real-time environments with constraints on time and computational resources.

---

##  Key AI Concepts

- Adversarial Search
- Minimax Algorithm
- Alpha-Beta Pruning
- Move Ordering Optimization
- Heuristic Evaluation Functions
- State Space Exploration
- Time-Constrained Decision Making

---

##  Features

- Human vs AI gameplay
- Three AI strategies:
  - Minimax
  - Alpha-Beta Pruning
  - Alpha-Beta with Node Ordering
- Mandatory capture rule enforcement
- Multi-jump capture support
- King promotion logic
- Configurable:
  - Time limit (1–3 seconds)
  - Search depth (5–9 plies)
- Detailed performance analytics:
  - Nodes expanded
  - Pruning events
  - Execution time
  - Recursion depth
- Optional Tkinter GUI visualization

---

##  System Architecture

The project is structured into four main components:

- **GameBoard**  
  Handles board representation, move generation, rules, and goal testing.

- **SearchToolBox**  
  Implements Minimax, Alpha-Beta pruning, and node ordering strategies.

- **OtherStuff**  
  Tracks performance analytics and search metrics.

- **PlayingTheGame**  
  Manages game flow, user interaction, and AI execution.

---

##  Heuristic Evaluation

The AI evaluates board states using a weighted scoring system:

| Piece Type   | Score |
|-------------|------|
| White Man   | -1   |
| White King  | -3   |
| Black Man   | +1   |
| Black King  | +3   |

- Positive score → favors AI (Black)
- Negative score → favors human (White)

---

## Performance Insights

- Minimax explores the largest number of nodes (highest cost)
- Alpha-Beta significantly reduces node expansions
- Node ordering improves pruning efficiency further

 Alpha-Beta with ordering provides the best performance

---

## How to Run

1. Install Python 3
2. Clone the repository:
```bash
git clone https://github.com/your-username/checkers-ai-agent.git

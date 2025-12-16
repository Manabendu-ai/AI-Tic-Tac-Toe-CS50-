# 🎮 Tic-Tac-Toe AI Game

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-00ADD8?style=for-the-badge&logo=python&logoColor=white)
![AI](https://img.shields.io/badge/AI-Minimax-FF6B6B?style=for-the-badge)
![CS50](https://img.shields.io/badge/Harvard-CS50-crimson?style=for-the-badge)

**An unbeatable Tic-Tac-Toe game powered by the Minimax Algorithm!**

*A project from Harvard's CS50 Introduction to Artificial Intelligence with Python*

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [How It Works](#-how-it-works) • [Algorithm](#-algorithm)

</div>

---

## 📚 About This Project

This project is part of **Harvard University's CS50's Introduction to Artificial Intelligence with Python** course. It demonstrates the implementation of the **Minimax algorithm** for adversarial search in a classic Tic-Tac-Toe game.

### 🎓 Course Information
- **Course**: CS50's Introduction to Artificial Intelligence with Python
- **Institution**: Harvard University
- **Topic**: Adversarial Search & Game Theory
- **Project**: Tic-Tac-Toe with Minimax AI

---

## 🌟 Features

- 🤖 **Unbeatable AI** - Powered by the Minimax algorithm with perfect play
- 🎨 **Beautiful GUI** - Clean, modern interface built with Pygame
- 🎯 **Smart Opponent** - AI calculates optimal moves in real-time
- 👥 **Choose Your Side** - Play as X or O
- 🔄 **Instant Replay** - Start a new game with one click
- ⚡ **Fast & Responsive** - Smooth gameplay experience

---

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- Pygame library

### Setup

1. **Clone the repository**
```bash
   git clone https://github.com/yourusername/tic-tac-toe-ai.git
   cd tic-tac-toe-ai
```

2. **Install dependencies**
```bash
   pip install pygame
```

3. **Download the font file**
   - Download `OpenSans-Regular.ttf` and place it in the project directory
   - Or download from [Google Fonts](https://fonts.google.com/specimen/Open+Sans)

4. **Run the game**
```bash
   python runner.py
```

---

## 🎮 How to Play

1. **Launch the game** by running `python runner.py`
2. **Choose your player** - Click "Play as X" or "Play as O"
3. **Make your move** - Click on any empty cell to place your mark
4. **Watch the AI respond** - The computer will make its optimal move
5. **Win, lose, or tie** - Try to beat the unbeatable AI!
6. **Play again** - Click "Play Again" to start a new round

---

## 🧠 How It Works

### Game Architecture
```
┌─────────────────┐
│   runner.py     │  ← Main game loop & GUI (Provided by CS50)
│   (Pygame UI)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  tictactoe.py   │  ← Game logic & AI (Student Implementation)
│  (Minimax AI)   │
└─────────────────┘
```

### Key Components

#### 🎯 `runner.py` - Game Interface (Provided by CS50)
- **Player Selection**: Choose to play as X or O
- **Board Rendering**: Visual 3×3 grid with interactive tiles
- **Game State Management**: Tracks turns, moves, and game completion
- **User Input Handling**: Mouse clicks for move selection

#### 🤖 `tictactoe.py` - AI Brain (Student Implementation)
Core functions implemented:
- `player(board)` - Determines whose turn it is
- `actions(board)` - Returns all possible moves
- `result(board, action)` - Returns resulting board state
- `winner(board)` - Checks for a winner
- `terminal(board)` - Checks if game is over
- `utility(board)` - Returns game score
- `minimax(board)` - Finds optimal move using Minimax algorithm

---

## 🔬 Algorithm

### Minimax Algorithm Explained

The AI uses the **Minimax algorithm** - a decision-making algorithm for turn-based, zero-sum games.
```python
def minimax(board):
    """
    Returns the optimal action for the current player on the board.
    Explores all possible game states to find the best move.
    """
    if terminal(board):
        return None
    
    current_player = player(board)
    
    if current_player == X:  # Maximizing player
        return move with highest score
    else:  # Minimizing player
        return move with lowest score
```

#### How It Works:

1. **🌳 Game Tree Exploration**
   - Explores all possible moves recursively
   - Evaluates each possible future game state
   - Uses depth-first search through the game tree

2. **📊 Score Assignment (Utility Function)**
   - `+1` → X wins (maximizer wins)
   - `-1` → O wins (minimizer wins)
   - `0` → Tie game

3. **🎯 Optimal Move Selection**
   - **X (Maximizer)**: Chooses the move leading to the highest utility
   - **O (Minimizer)**: Chooses the move leading to the lowest utility
   - Uses `max_value()` and `min_value()` helper functions

4. **♾️ Perfect Play**
   - Guarantees optimal strategy for both players
   - AI never loses when playing optimally
   - Best outcome against perfect play is a tie

### Minimax Pseudocode
```
function MINIMAX(board):
    if TERMINAL(board):
        return UTILITY(board)
    
    if player is MAX:
        for each action in ACTIONS(board):
            value = MIN-VALUE(RESULT(board, action))
        return action with maximum value
    
    if player is MIN:
        for each action in ACTIONS(board):
            value = MAX-VALUE(RESULT(board, action))
        return action with minimum value
```

---

## 📁 Project Structure
```
tic-tac-toe-ai/
│
├── runner.py              # Main game with Pygame GUI (CS50 provided)
├── tictactoe.py          # Game logic & Minimax AI (Student implementation)
├── OpenSans-Regular.ttf  # Font file for UI
├── README.md             # This file!
└── requirements.txt      # Python dependencies
```

---

## 🎨 Color Scheme

| Element | Color | Hex Code |
|---------|-------|----------|
| Background | Black | `#000000` |
| Text & Grid | White | `#FFFFFF` |
| Buttons | White BG / Black Text | `#FFFFFF` / `#000000` |

---

## 🛠️ Technologies Used

- **Python 3.x** - Core programming language
- **Pygame** - Game development framework
- **Minimax Algorithm** - Adversarial search algorithm
- **Game Theory** - Zero-sum game principles

---

## 🎯 Project Requirements

This project fulfills the CS50 AI requirements by implementing:

✅ **Complete Implementation**
- [x] `player(board)` - Returns current player
- [x] `actions(board)` - Returns set of valid moves
- [x] `result(board, action)` - Returns new board state
- [x] `winner(board)` - Determines winner if exists
- [x] `terminal(board)` - Checks if game is over
- [x] `utility(board)` - Returns final game score
- [x] `minimax(board)` - Implements optimal AI strategy

✅ **Algorithm Correctness**
- AI plays optimally using Minimax
- Correctly evaluates all game states
- Handles edge cases (first move, endgame, etc.)

---

## 🧪 Testing the AI

Challenge yourself! Try these strategies:

1. **Corner Opening** - Start in a corner (optimal strategy)
2. **Center Control** - Take the center first
3. **Edge Play** - Try starting from the edges (suboptimal)
4. **Fork Strategy** - Create multiple winning threats

**Spoiler Alert**: With perfect play from both sides, the game always ends in a tie! 🤝

---

## 📚 Learning Objectives

This project teaches:

- **Adversarial Search**: Understanding games as search problems
- **Minimax Algorithm**: Optimal decision-making in competitive scenarios
- **Game Theory**: Zero-sum games and optimal strategies
- **Recursion**: Deep recursive tree exploration
- **Algorithm Analysis**: Time complexity and optimization
- **Python Programming**: Working with complex data structures

---

## 🎓 CS50 AI Course Topics Covered

- ✅ Search algorithms
- ✅ Adversarial search
- ✅ Game trees
- ✅ Minimax algorithm
- ✅ Game theory fundamentals
- ✅ Optimization strategies

---

## 📖 Additional Resources

### CS50 AI Resources
- [CS50 AI Course Website](https://cs50.harvard.edu/ai/)
- [CS50 AI YouTube Playlist](https://www.youtube.com/playlist?list=PLhQjrBD2T382Nz7z1AEXmioc27axa19Kv)
- [Project Specification](https://cs50.harvard.edu/ai/2024/projects/0/tictactoe/)

### Algorithm Resources
- [Minimax Algorithm - Wikipedia](https://en.wikipedia.org/wiki/Minimax)
- [Game Theory Basics](https://en.wikipedia.org/wiki/Game_theory)
- [Adversarial Search - Stanford](http://aima.cs.berkeley.edu/)

---

## 🤝 Academic Honesty

This project was completed as part of Harvard's CS50 AI course. If you're currently taking the course:

⚠️ **Please follow CS50's Academic Honesty policy**
- Do not copy this code if you're taking the course
- Use this as reference only after completing your own implementation
- Understand the concepts, don't just copy solutions

[CS50 Academic Honesty Policy](https://cs50.harvard.edu/ai/2024/honesty/)

---

## 📝 License

This project is part of CS50's curriculum. The course materials are:
- **Copyright**: © Harvard University
- **Course**: CS50's Introduction to Artificial Intelligence with Python

My implementation is shared for educational purposes.

---

## 👨‍💻 Author

**Manabendu Karfa**
- GitHub: [@yourusername](https://github.com/Manabendu-ai)
- CS50 Student
- Project: Tic-Tac-Toe (Week 0 - Search)

---

## 🙏 Acknowledgments

- **Harvard University** - For providing the excellent CS50 AI course
- **David J. Malan** - CS50 Course Instructor
- **Brian Yu** - CS50 AI Course Instructor
- **CS50 Team** - For the `runner.py` implementation and course materials

---

## 🎉 Fun Facts

- 📊 There are **255,168** possible Tic-Tac-Toe games
- 🤖 The AI explores the **entire game tree** for each move
- 🎯 A perfect game always results in a **tie**
- ⚡ Minimax evaluates up to **549,946** positions for the first move
- 🏆 Tic-Tac-Toe was "solved" in 1952 by OXO, the first video game

---

<div align="center">

### ⭐ If this helped you understand Minimax, give it a star!

**Part of Harvard CS50's Introduction to Artificial Intelligence with Python**

Made with 🧠 and Python

[Back to Top ⬆️](#-tic-tac-toe-ai-game)

</div>

# 🎮 Tic-Tac-Toe AI Game

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-00ADD8?style=for-the-badge&logo=python&logoColor=white)
![AI](https://img.shields.io/badge/AI-Minimax-FF6B6B?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**An unbeatable Tic-Tac-Toe game powered by the Minimax Algorithm!**

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [How It Works](#-how-it-works) • [Algorithm](#-algorithm)

</div>

---

## 🌟 Features

- 🤖 **Unbeatable AI** - Powered by the Minimax algorithm with perfect play
- 🎨 **Beautiful GUI** - Clean, modern interface built with Pygame
- 🎯 **Smart Opponent** - AI calculates optimal moves in real-time
- 👥 **Choose Your Side** - Play as X or O
- 🔄 **Instant Replay** - Start a new game with one click
- ⚡ **Fast & Responsive** - Smooth gameplay experience

---

## 🎬 Demo

### Game Start Screen
![Game Start](https://via.placeholder.com/600x400/1a1a1a/ffffff?text=Choose+Your+Player)

### Gameplay
![Gameplay](https://via.placeholder.com/600x400/1a1a1a/ffffff?text=Tic+Tac+Toe+Gameplay)

### Game Over
![Game Over](https://via.placeholder.com/600x400/1a1a1a/ffffff?text=Game+Over+Screen)

> **Note:** Replace the placeholder images above with your actual screenshots or GIFs!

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
│   runner.py     │  ← Main game loop & GUI
│   (Pygame UI)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  tictactoe.py   │  ← Game logic & AI
│  (Minimax AI)   │
└─────────────────┘
```

### Key Components

#### 🎯 `runner.py` - Game Interface
- **Player Selection**: Choose to play as X or O
- **Board Rendering**: Visual 3×3 grid with interactive tiles
- **Game State Management**: Tracks turns, moves, and game completion
- **User Input Handling**: Mouse clicks for move selection

#### 🤖 `tictactoe.py` - AI Brain
- **Minimax Algorithm**: Calculates optimal moves
- **Game State Functions**: Board evaluation and move validation
- **Winner Detection**: Checks all possible winning conditions
- **Action Generation**: Finds all available moves

---

## 🔬 Algorithm

### Minimax Algorithm Explained

The AI uses the **Minimax algorithm** - a decision-making algorithm for turn-based games.
```python
def minimax(board):
    """
    Finds the optimal move by exploring all possible future game states
    """
    if game is over:
        return score
    
    if maximizing player (X):
        return move with highest score
    else:
        return move with lowest score
```

#### How It Works:

1. **🌳 Game Tree Exploration**
   - Explores all possible moves and their outcomes
   - Recursively evaluates future game states

2. **📊 Score Assignment**
   - `+1` → X wins
   - `-1` → O wins
   - `0` → Tie game

3. **🎯 Optimal Move Selection**
   - **X (Maximizer)**: Chooses the move with the highest score
   - **O (Minimizer)**: Chooses the move with the lowest score

4. **♾️ Perfect Play**
   - Guarantees optimal strategy
   - AI never loses when playing optimally

### Example Game Tree
```
         Current Board
              |
     ┌────────┼────────┐
     │        │        │
   Move 1   Move 2   Move 3
     │        │        │
  [+1/0/-1] [+1/0/-1] [+1/0/-1]
```

---

## 📁 Project Structure
```
tic-tac-toe-ai/
│
├── runner.py              # Main game with Pygame GUI
├── tictactoe.py          # Game logic & Minimax AI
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
- **Minimax Algorithm** - AI decision-making
- **Object-Oriented Programming** - Clean code architecture

---

## 🎯 Game Features Breakdown

### ✅ Implemented Features
- [x] Player vs AI gameplay
- [x] Minimax algorithm with perfect play
- [x] Interactive GUI with Pygame
- [x] Win/Tie detection
- [x] Game restart functionality
- [x] Player selection (X or O)

### 🚧 Future Enhancements
- [ ] Difficulty levels (Easy, Medium, Hard)
- [ ] Player vs Player mode
- [ ] Score tracking across games
- [ ] Sound effects and animations
- [ ] Alpha-Beta pruning for faster AI
- [ ] Customizable themes

---

## 🧪 Testing the AI

Want to see if you can beat the AI? Here are some strategies to try:

1. **Corner Opening** - Start in a corner
2. **Center Control** - Take the center first
3. **Edge Play** - Try starting from the edges
4. **Fork Strategy** - Create multiple winning opportunities

**Spoiler Alert**: The AI plays perfectly, so the best you can achieve is a tie! 🤝

---

## 📚 Learning Resources

- [Minimax Algorithm Explained](https://www.geeksforgeeks.org/minimax-algorithm-in-game-theory-set-1-introduction/)
- [Pygame Documentation](https://www.pygame.org/docs/)
- [Game Theory Basics](https://en.wikipedia.org/wiki/Game_theory)

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

---

## 🙏 Acknowledgments

- Inspired by classic Tic-Tac-Toe gameplay
- Built as a learning project for AI algorithms
- Thanks to the Pygame community for excellent documentation

---

## 🎉 Fun Facts

- 📊 There are **255,168** possible Tic-Tac-Toe games
- 🤖 The AI explores the **entire game tree** for each move
- 🎯 A perfect game always results in a **tie**
- ⚡ Minimax evaluates up to **549,946** positions for the first move

---

<div align="center">

### ⭐ If you enjoyed this project, give it a star!

Made with ❤️ and Python

[Back to Top ⬆️](#-tic-tac-toe-ai-game)

</div>

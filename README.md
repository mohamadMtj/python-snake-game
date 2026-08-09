# python-snake-game
A classic Snake game built with Python and Turtle graphics featuring score tracking, collision detection, and a high score system.
# 🐍 Python Snake Game

A classic **Snake Game** built with Python using the built-in Turtle graphics library.

The player controls the snake using the arrow keys, collects food to increase the score, and must avoid hitting the walls or its own tail.

This project was created as part of my Python learning journey to practice Object-Oriented Programming, classes, modules, collision detection, and game development concepts.

---

## 🎮 Features

- 🐍 Classic Snake gameplay
- ⌨️ Arrow-key controls
- 🍎 Randomly generated food
- 📈 Score tracking
- 🏆 Persistent high score
- 💥 Wall collision detection
- 🐍 Snake tail collision detection
- 🔄 Automatic snake growth
- 🧩 Modular project structure
- 🖥️ Turtle-based graphical interface

---

## 🛠 Technologies Used

- Python 3
- Turtle Graphics
- Object-Oriented Programming (OOP)

---

## 📂 Project Structure

```text
python-snake-game/
│
├── main.py
├── snake.py
├── food.py
├── scoreboard.py
├── data.txt
└── README.md
```

### File Overview

| File | Description |
|------|-------------|
| `main.py` | Main game loop and collision detection |
| `snake.py` | Snake creation, movement, growth, and controls |
| `food.py` | Creates and randomly moves the food |
| `scoreboard.py` | Handles score and high score |
| `data.txt` | Stores the highest score |

---

## 🎮 Controls

| Key | Action |
|-----|--------|
| ⬆️ Up | Move Up |
| ⬇️ Down | Move Down |
| ⬅️ Left | Move Left |
| ➡️ Right | Move Right |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/python-snake-game.git
```

### 2. Navigate to the project

```bash
cd python-snake-game
```

### 3. Run the game

```bash
python main.py
```

---

## 🎯 How to Play

1. Run the program.
2. Control the snake using the arrow keys.
3. Eat the food to increase your score.
4. Each food increases the snake's length.
5. Avoid hitting the walls.
6. Avoid hitting the snake's own tail.
7. Try to beat your high score!

---

## 🧠 Learning Objectives

This project helped me practice:

- Object-Oriented Programming
- Classes and Objects
- Class Methods
- Python Modules
- Importing Classes
- Lists
- Loops
- Conditional Statements
- Random Number Generation
- Keyboard Events
- Collision Detection
- File Handling
- Persistent Data
- Game Loops

---

## 🏗️ OOP Structure

The project is divided into separate classes, each responsible for a specific part of the game.

### 🐍 Snake

Responsible for:

- Creating the snake
- Moving the snake
- Changing direction
- Extending the snake
- Resetting the snake

The snake is composed of multiple Turtle segments and moves by updating the position of each segment. 

### 🍎 Food

The Food class creates a small circular object and places it at random coordinates on the screen whenever the snake eats it. :contentReference[oaicite:3]{index=3}

### 🏆 Scoreboard

The Scoreboard class manages the current score and high score. The high score is stored in `data.txt` so it can persist between game sessions. :contentReference[oaicite:4]{index=4}

---

## 🔄 Game Logic

The main game loop continuously:

1. Updates the screen.
2. Moves the snake.
3. Checks for food collision.
4. Increases the snake's length.
5. Updates the score.
6. Checks for wall collisions.
7. Checks for tail collisions.

These interactions are handled in the main game loop. :contentReference[oaicite:5]{index=5}

---

## 📌 Future Improvements

Possible improvements for future versions:

- 🔊 Sound effects
- 🎨 Improved graphics
- ⚡ Increasing difficulty
- ⏱️ Speed progression
- ⏸️ Pause button
- 🎮 WASD controls
- 🏅 Multiple high scores
- 🌐 Online leaderboard
- 🖥️ More advanced GUI
- 🎨 Custom themes

---

## 👨‍💻 Author

**Mohamad Mtj**

Computer Engineering Student  
Front-End Developer | Python Learner | Linux & Networking Enthusiast

---

## ⭐ Support

If you enjoyed this project, consider giving it a ⭐ on GitHub.

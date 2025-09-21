# 🐢 Turtle Crossing Game

A simple Python arcade game built with the `turtle` graphics module.  
Inspired by the classic *Frogger*, the player controls a turtle trying to cross a busy road full of cars.  

---

## 🎮 Gameplay

- Control the turtle using **W** to move upwards.
- Avoid the moving cars that spawn randomly from the right side.
- Each time the turtle reaches the top safely, the level increases and the cars move faster.
- The game ends when the turtle collides with a car.

---

## 🗂️ Project Structure

turtle-crossing/
│── main.py # Main game loop and logic
│── player.py # Player (turtle) class
│── car_manager.py # Handles car creation and movement
│── scoreboard.py # Displays level and game over screen


---

## ▶️ How to Run

1. Make sure you have **Python 3** installed.
2. Clone or download this repository.
3. Run the game:

```bash
python main.py
📦 Requirements
No external libraries needed.

Uses only Python’s built-in turtle and time modules.

🖼️ Preview
The turtle starts at the bottom of the screen.

Cars spawn randomly from the right and move left.

Each level increases car speed.


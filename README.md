# 🎮 Snake Game — Data Structures Project

A console-based Snake Game developed in C++ as part of the Data Structures course.  
The project demonstrates the practical implementation of fundamental data structures and game logic concepts through an interactive gameplay experience.

---

# 🎯 Game Overview

The player controls a continuously moving snake inside a bordered grid.  
The main objective is to collect food items while avoiding collisions with:
- Walls
- The snake’s own body
- Obstacles

The game becomes more difficult as the player progresses through levels.

---

# ✨ Features

- 🍎 Multiple food types:
  - Normal Food 🍎
  - Bonus Food 🍊
  - Super Food ⭐
- 📈 Dynamic scoring system
- 🚀 Level progression with increasing speed
- 🧱 Obstacle generation in higher levels
- 🏆 Session leaderboard
- ⏸ Pause & Restart functionality
- 🎮 Supports both Arrow Keys and WASD controls
- 💻 Cross-platform keyboard input handling
- 🎨 Console rendering using ANSI escape codes

---

# 🛠 Data Structures Used

## 1. Doubly Linked List
Used to represent the snake’s body efficiently.

Features:
- Fast insertion/removal
- Efficient snake movement
- Dynamic snake growth
- Collision detection

---

## 2. Queue (FIFO)
Used as a movement direction buffer.

Features:
- Stores player inputs in order
- Prevents invalid reverse movements
- Limited queue size for responsive gameplay

---

## 3. Stack (LIFO)
Used to store score history.

Features:
- Stores latest scores
- Dynamic memory allocation
- Limited to recent 50 scores

---

## 4. Binary Search Tree (BST)
Used for the leaderboard system.

Features:
- Automatically sorted scores
- Efficient insertion
- Reverse inorder traversal for rankings

---

# ⚙️ Game Engine

The Game Engine controls:
- Snake movement
- Collision detection
- Food spawning
- Score updates
- Level progression
- Obstacle generation
- Game states management

The game difficulty increases every 5 collected food items.

---

# 🎮 Controls

| Key | Action |
| Arrow Keys / WASD | Move Snake |
| P | Pause |
| R | Restart |
| L | Leaderboard |
| Q | Quit |

---

# 🖥️ Game States

The game uses a state-based system including:
- MENU
- NAME INPUT
- PLAYING
- PAUSED
- GAME OVER
- LEADERBOARD

---

# 🧩 Technologies Used

- C++
- Object-Oriented Programming (OOP)
- Data Structures & Algorithms
- ANSI Escape Codes
- STL & Chrono Library

---

# 🚀 Main Loop

The main loop continuously:
1. Processes user input
2. Updates game logic
3. Renders the game board
4. Controls movement timing

This ensures smooth and responsive gameplay.

---

# 📄 Project Report

[(https://drive.google.com/drive/folders/1wrDo2IouLwn57f1bA7y0_mQZmd7yeng5?usp=drive_link)]

---

# 📸 Screenshots

<img width="830" height="632" alt="Screenshot 2026-05-01 233530" src="https://github.com/user-attachments/assets/ab8d4219-7948-43cc-be10-dbda45408411" />
<img width="697" height="532" alt="Screenshot 2026-05-01 233605" src="https://github.com/user-attachments/assets/2ad06917-88f3-4b90-80ad-ab55db7bc335" />
<img width="1439" height="809" alt="Screenshot 2026-05-01 234004" src="https://github.com/user-attachments/assets/78e23b8b-138d-4c42-b4cc-04faa52a74c1" />
<img width="1279" height="779" alt="Screenshot 2026-05-01 234209" src="https://github.com/user-attachments/assets/947553ab-fb60-4c9a-af12-1d307d581b8b" />
<img width="1405" height="874" alt="Screenshot 2026-05-01 234401" src="https://github.com/user-attachments/assets/b4528e06-69f7-4857-b8df-da52a21c41c3" />
<img width="1332" height="801" alt="Screenshot 2026-05-01 234520" src="https://github.com/user-attachments/assets/7cbe4a4b-c1a9-4cd6-b782-ebd5d272929c" />
<img width="1354" height="868" alt="Screenshot 2026-05-01 234757" src="https://github.com/user-attachments/assets/f7451c53-8525-43dd-bc86-c19698bb200a" />
<img width="1356" height="854" alt="Screenshot 2026-05-01 234907" src="https://github.com/user-attachments/assets/9b04611f-af03-4a31-b0d3-ffe2a748bf3f" />
<img width="659" height="583" alt="Screenshot 2026-05-01 235701" src="https://github.com/user-attachments/assets/76909307-af93-4a29-a715-546e545123bc" />

---

# 💻 Author

Faculty of Engineering — Cairo University  
Electrical Power Department

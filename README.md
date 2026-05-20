# 🎮 2D Runner Adventure Game

An exciting, lightweight, and responsive 2D endless runner web-based game built with pure HTML5, CSS3, and Vanilla JavaScript. Jump over obstacles, beat your high score, and enjoy immersive retro sound effects!

---

## 📸 Gameplay Preview

Here is a quick preview of the game action in real-time:

![Gameplay Demo](09-13-09-ezgif.com-video-to-gif-converter.gif)

---

## ✨ Features

*   **🏃 Dynamic Sprite Animations:** Smooth transitions between running, jumping, and death states using high-quality frame-by-frame PNG sequences.
*   **🏔️ Infinite Scrolling Background:** Seamlessly scrolling landscape effect using CSS background updates for a realistic sense of movement.
*   **🔥 Procedural Obstacles:** Spawning and scrolling hazardous fire obstacles (`flame.gif`) to challenge the player's reflexes.
*   **🎯 Real-time Score System:** A dynamic scoring system that increments over time as long as you stay alive.
*   **🔊 Immersive Retro Sound Effects:** Custom soundtracks and retro audio effects for running, jumping, and crashing.
*   **🔄 Instant Restart:** Smooth Game Over screen with a score summary and a "Try Again" option.

---

## 🛠️ Technology Stack

This project is built from scratch without any heavy external libraries or game engines, utilizing pure web standards:

| Technology | Purpose / Usage |
| :--- | :--- |
| **HTML5** | Game structure, player container, obstacles, scoring, and UI components. |
| **CSS3** | Visual design, absolute positioning, responsive sizing (`100vw`/`100vh`), and background animation. |
| **Vanilla JavaScript** | Game loop, coordinate calculations, collision detection, event handlers, and game-state management. |

---

## 📂 Project Structure

Here is a map of the project files and assets:

```text
2D-Game/
│
├── 📄 index.html             # Main entry point (Game UI and DOM elements)
├── 🎨 style.css              # Custom styling, viewport setup, and layout
├── ⚙️ script.js               # Game loop, logic, input handling, and collisions
│
├── 📂 Sprite Assets/         # Character animation frames
│   ├── 🖼️ Run (1)-(8).png    # Running animation frames
│   ├── 🖼️ Jump (1)-(12).png  # Jumping animation frames
│   └── 🖼️ Dead (1)-(10).png  # Game over / death animation frames
│
├── 📂 Obstacles & BG/
│   ├── 🖼️ background.png     # Parallax-style scrolling background
│   └── 🖼️ flame.gif          # Fire obstacles generated dynamically
│
├── 📂 Sound Effects/
│   ├── 🎵 run.mp3            # Background running sound (loops)
│   ├── 🎵 jump.mp3           # Jumping action sound
│   └── 🎵 dead.mp3           # Crash / game over sound
│
└── 📋 Other/
    ├── 🖼️ icons8-game-controller-16.png  # Game browser favicon
    ├── 🖼️ 09-13-09-ezgif.com-video-to-gif-converter.gif # Gameplay demo GIF
    └── ⚙️ .gitignore          # Version control ignore list
```

---

## 🎮 Controls & How to Play

### Keyboard Controls
*   **`ENTER` Key:** Start the game.
*   **`SPACEBAR` Key:** Jump over fire obstacles.

---

### 🕹️ How to Play

1.  Open the `index.html` file in any modern web browser.
2.  Press **`ENTER`** to start running. The background will begin to scroll, and obstacles will start spawning.
3.  As the fire obstacles (`flame.gif`) approach, press the **`SPACEBAR`** to jump over them.
4.  Timing is key! If you hit an obstacle, your character will crash, and the **Game Over** screen will display your final score.
5.  Click the **`Try Again`** button to instantly restart and beat your previous high score!

---

## 🚀 How to Run the Project Locally

Since the project is built with pure web technologies, no server environment or installation is required:

1.  **Clone or Download** this repository.
2.  Navigate to the folder and **double-click** on `index.html` to open it in your browser.
3.  Have fun playing! 🎮

---

## 🛠️ Future Enhancements

- [ ]  **Dynamic Difficulty:** Increase game/scroll speed as the score increases.
- [ ]  **Collectibles:** Add coins or stars to collect for bonus points.
- [ ]  **Persistent Highscore:** Use browser `localStorage` to save the player's highest score.
- [ ]  **Mobile Controls:** Touch-to-jump controls for mobile web browsers.
- [ ]  **Diverse Obstacles:** Add different types of obstacles with varying heights and speeds.

---

## ✍️ Author

*   **Ashini Sudusingha** - *Full-Stack Software Engineer*

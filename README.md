# 🌌 Black Hole Simulation — HTML / CSS / JavaScript

A fully interactive 2D black-hole simulation built using HTML5 Canvas and vanilla JavaScript.  
This project visualizes gravity, orbital motion, and accretion-disk effects using simple but satisfying physics.

You can **spawn asteroids**, **drag the black hole around with your mouse**, and **tweak physics parameters in real time**.

---

## 🎮 Features

- **Inverse-square gravity simulation**
- **Drag-to-move black hole**
- **Click-to-spawn asteroids** (with optional velocity multiplier)
- **Dynamic event horizon** (objects are removed when crossing it)
- **Accretion disk** rendered using rotating particles
- **Real-time parameter sliders**
  - Gravity Strength  
  - Event Horizon Radius  
  - Accretion Disk Speed  
  - Spawn Velocity Multiplier
- **Clear Asteroids** button for resetting the scene

---

## 🧪 How It Works

The physics under the hood are intentionally simple but expressive:

- Every asteroid experiences **inverse-square gravitational attraction**
- Their velocity updates each frame based on the black hole’s position
- Once an asteroid crosses the **event horizon**, it gets removed
- The accretion disk uses **rotating particle effects** to simulate energy buildup around the hole
- Canvas is continuously redrawn to generate smooth orbital motion

---

## 📁 Project Structure

- blackhole.html
  - Main UI and canvas
- blackhole.css
  - Styling for layout + control panel
- blackhole.js
  - Physics, rendering, interaction logic


---

## 🚀 How to Run

1. Clone or download the repo
2. Open `blackhole.html` in any modern browser (Chrome, Edge, Firefox, etc.)
3. Start spawning asteroids and messing with the sliders!

No build steps. No dependencies. Just clean, lightweight browser code.

---

## 🎨 Controls

- **Click on canvas:** Spawn an asteroid  
- **Click + drag on canvas:** Move the black hole  
- **Sliders:** Adjust gravity, horizon size, disk speed, and spawn velocity  
- **Clear Asteroids:** Remove all objects from the simulation  

---

## 💡 Ideas for Expansion

If you want to keep building on this:

- Add realistic orbital prediction lines  
- Add sound effects when asteroids get consumed  
- Render multiple black holes with combined gravity  
- Add stellar objects like comets or planets  
- Add collision detection between asteroids  

---

## 📜 License

MIT License — free to use, remix, and build on.

---

Enjoy watching the universe implode one asteroid at a time. 🚀🕳️

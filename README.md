<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=200&color=0:080808,45:171126,100:49316B&text=SPIDER%20WEB&fontColor=F3E9FF&fontSize=58&fontAlignY=45&desc=An%20interactive%20canvas%20particle%20experiment&descAlignY=68&descSize=15&animation=fadeIn" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3000&pause=1000&color=C9A7FF&center=true&vCenter=true&width=550&lines=60+Animated+Radial+Arms;Cursor-Reactive+Motion;Twinkling+Particle+Background;Built+with+Vanilla+JavaScript" />

<br/><br/>

<img src="https://img.shields.io/badge/HTML5-Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-Animation-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Dependencies-None-7956A8?style=for-the-badge" />

</div>

---

## ✦ About the Project

**Spider Web** is a small interactive animation experiment built using HTML5 Canvas and vanilla JavaScript.

It creates a glowing, web-like structure made of animated radial lines. The centre of the structure smoothly follows the user's cursor, while individual arms move with spring-like motion.

A dark background filled with randomly positioned twinkling stars adds depth to the animation.

The project explores how simple mathematical calculations, particle movement, and canvas rendering can produce an engaging interactive visual experience — without using external libraries.

## ✨ Features

- **Interactive Cursor Tracking:** The animation centre smoothly follows pointer movement.
- **Radial Particle Structure:** 60 animated arms extend outward from the centre.
- **Spring-Based Motion:** Velocity and damping create smooth, organic movement.
- **Dynamic Rotation:** Small random angle variations prevent the arms from appearing rigid.
- **Twinkling Stars:** 140 background particles create a subtle starfield effect.
- **Glowing Visuals:** Canvas shadows and a bright central core create a luminous appearance.
- **Responsive Canvas:** The canvas adjusts to browser window resizing.
- **Lightweight Implementation:** Built using native browser technologies without external dependencies.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Full-screen layout and styling |
| JavaScript | Animation logic and interaction |
| HTML5 Canvas API | Drawing particles, lines and glowing effects |
| RequestAnimationFrame | Continuous browser animation |

---

## 📁 Project Structure

```text
spider-web/
│
├── index.html
├── style.css
└── script.js
```

### File Overview

| File | Description |
|---|---|
| `index.html` | Defines the canvas element and loads the JavaScript file. |
| `style.css` | Removes default spacing and creates a full-screen dark background. |
| `script.js` | Handles particle generation, pointer tracking, animation and canvas rendering. |

---

## ⚙️ How It Works

The animation is created through a continuous JavaScript rendering loop.

### 1. Canvas Initialization

The application obtains a 2D rendering context from the HTML canvas and sets its dimensions to match the browser window.

### 2. Radial Arm Generation

The application generates 60 arms distributed around a central point.

Each arm maintains:

- Base angle.
- Current angle.
- Radius.
- X and Y coordinates.
- Horizontal and vertical velocity.

### 3. Cursor Interaction

When the pointer moves, the target position is updated.

The animation centre gradually moves towards that target:

```javascript
centerX += (targetX - centerX) * 0.12;
centerY += (targetY - centerY) * 0.12;
```

This interpolation creates smooth cursor-following movement.

### 4. Spring-Based Animation

Each arm moves towards its calculated target position using velocity, acceleration and damping.

```javascript
arm.vx += (targetArmX - arm.x) * 0.12;
arm.vy += (targetArmY - arm.y) * 0.12;

arm.vx *= 0.82;
arm.vy *= 0.82;
```

This creates the flexible movement of the radial structure.

### 5. Starfield Background

The application generates 140 small particles with different positions, sizes and twinkle speeds.

Their opacity changes over time to create a subtle animated background.

### 6. Continuous Rendering

`requestAnimationFrame()` repeatedly executes the animation loop, allowing the browser to update the canvas smoothly.

---

## 🚀 Getting Started

No package installation, build tools or external dependencies are required.

### Option 1: Open Directly

1. Clone the repository.

```bash
git clone https://github.com/varshiniv-dev/spider-web.git
```

2. Navigate into the project.

```bash
cd spider-web
```

3. Open `index.html` in your browser.

### Option 2: Using VS Code

1. Open the project folder in VS Code.
2. Open `index.html`.
3. Run it using the Live Server extension.

Move your mouse around the browser window to interact with the animation.

---

## 🧠 Concepts Explored

This project demonstrates practical applications of:

- HTML5 Canvas rendering.
- JavaScript animation loops.
- Particle systems.
- Trigonometry and angular positioning.
- Coordinate calculations.
- Velocity and damping.
- Pointer event handling.
- Responsive canvas dimensions.
- Dynamic visual effects.

---

## 🔭 Possible Improvements

Ideas for future development:

- Add interactive colour themes.
- Introduce adjustable particle density.
- Add touch interaction for mobile devices.
- Implement connection lines between nearby particles.
- Add controls for animation speed and glow intensity.
- Optimize animation rendering for different screen sizes.

---

## 👩‍💻 Author

**Varshini V**  
Computer Science & Engineering Undergraduate

- GitHub: [@varshiniv-dev](https://github.com/varshiniv-dev)
- LinkedIn: [Varshini V](https://www.linkedin.com/in/varshini-v-cs)
- Portfolio: [varshiniv.dev](https://varshiniv.dev)

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:49316B,50:171126,100:080808&height=100&section=footer" />

*Small experiments. Interesting interactions. Creative code.*

</div>

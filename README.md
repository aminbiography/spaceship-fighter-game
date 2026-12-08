<p align="center">  
  <img src="https://img.shields.io/badge/aminbiography%20%7C%20Repository-16-skyblue?style=for-the-badge&labelColor=green" alt="aminbiography | Repository No. 16">
  <img src="https://img.shields.io/badge/Development-Study--Based%20Development-purple?style=for-the-badge&labelColor=green" alt="Study-Based Development">
</p> 

<p align="center">
  <img src="https://img.shields.io/static/v1?label=aminbiography%20%7C%20Repository&message=20&color=skyblue&style=for-the-badge&labelColor=green" alt="aminbiography | Repository No. 20">

  <img src="https://img.shields.io/badge/Development-Study--Based%20Development-purple?style=for-the-badge&labelColor=green" alt="Study-Based Development">
</p>

---

# Spaceship Fighter Game 
## JavaScript Canvas Arcade Game

A browser-based **Spaceship Fighter Game** developed using HTML5, CSS3, and vanilla JavaScript. The game features a player-controlled spaceship, randomly generated enemy spaceships, real-time movement, collision detection, score tracking, and a game-over system.

Built with the HTML5 Canvas API, the game creates a simple arcade-style space environment with keyboard and touchscreen controls.

## Live Demo

[Play Spaceship Fighter Game](https://aminbiography.github.io/spaceship-fighter-game/)

## Project Overview

Spaceship Fighter Game is a lightweight browser-based arcade game in which the player controls a spaceship positioned near the bottom of the game area.

Enemy spaceships appear randomly at the top of the canvas and move downward. The player must navigate horizontally to interact with incoming enemies and avoid allowing too many enemies to pass through the game area.

The game tracks the player's score and missed enemies. When the number of missed enemies reaches the defined limit, the game displays a Game Over message and provides an option to refresh the game.

## Project Objective

**The objective of this project is to develop an interactive browser-based arcade game for coding exploration, research, and practical experimentation with web-based game development. It provides an opportunity to explore HTML5 Canvas rendering, JavaScript game logic, keyboard event handling, collision detection, animation loops, and responsive controls while understanding the core principles and techniques involved in creating interactive browser games.**

## Features

- **Player-Controlled Spaceship:** Move the spaceship horizontally within the game area.
- **Random Enemy Generation:** Generate enemy spaceships at random horizontal positions.
- **Continuous Enemy Movement:** Move enemy spaceships downward across the canvas.
- **Collision Detection:** Detect intersections between the player spaceship and enemy spaceships.
- **Score Tracking:** Increase the score by 5 points when the player collides with an enemy.
- **Missed Enemy Tracking:** Count enemies that reach the bottom of the game area.
- **Game Over System:** End the game after two enemies are missed.
- **Visual Spark Effect:** Display a yellow circular effect when a collision occurs.
- **Keyboard Controls:** Navigate using the left and right arrow keys.
- **Touchscreen Controls:** Provide on-screen directional buttons for mobile interaction.
- **Refresh Game:** Reload the page to start a new game.
- **Responsive Canvas:** Adjust the canvas dimensions when the browser window is resized.

## Game Controls

| Control | Action |
|---|---|
| Left Arrow | Move spaceship left |
| Right Arrow | Move spaceship right |
| Left On-Screen Button | Move spaceship left |
| Right On-Screen Button | Move spaceship right |
| Refresh Game | Reload and restart the game |

## Game Mechanics

### 1. Player Movement

The player controls a blue triangular spaceship positioned near the bottom of the canvas.

The spaceship moves horizontally according to the keyboard input or on-screen directional controls. Boundary conditions prevent the spaceship from moving outside the canvas.

### 2. Enemy Generation

Enemy spaceships are generated at random horizontal positions above the visible canvas.

The game uses `Math.random()` to determine their starting positions. New enemies are generated at a fixed interval of 1500 milliseconds.

### 3. Enemy Movement

Enemy spaceships move vertically downward at a predefined speed.

Each enemy is represented by a gray triangular shape rendered using Canvas drawing methods.

### 4. Collision Detection

The game checks whether the player's spaceship intersects an enemy spaceship.

When a collision occurs:

- A yellow spark effect is drawn.
- The score increases by 5 points.
- The score display is updated.
- The collided enemy is removed from the enemy array.

### 5. Missed Enemy Detection

When an enemy reaches the bottom of the canvas, it is counted as a missed enemy and removed from the game.

The game ends when the missed enemy count reaches two.

### 6. Game Over

When the game-over condition is triggered:

- The game-over message becomes visible.
- The refresh button appears.
- The player can reload the page to restart the game.

## Logical Functions

The JavaScript implementation uses several functions and conditional statements to manage gameplay, rendering, movement, collision detection, and game state.

### 1. `resizeCanvas()`

**Purpose:** Adjusts the canvas dimensions according to the browser window size.

**Logical process:**
- Reads the current browser viewport dimensions.
- Sets the canvas width to 90% of the viewport width.
- Sets the canvas height to 70% of the viewport height.
- Runs initially and whenever the browser window is resized.

```javascript
function resizeCanvas() {
    canvas.width = window.innerWidth * 0.9;
    canvas.height = window.innerHeight * 0.7;
}

window.addEventListener('resize', resizeCanvas);
resizeCanvas();
```

### 2. `spawnEnemy()`

**Purpose:** Creates an enemy spaceship at a random horizontal position.

**Logical process:**
- Generates a random X-coordinate within the canvas boundaries.
- Places the enemy above the visible canvas.
- Adds the enemy object to the `enemies` array.

```javascript
function spawnEnemy() {
    const enemyX = Math.random() * (canvas.width - enemyWidth);

    enemies.push({
        x: enemyX,
        y: -enemyHeight
    });
}
```

### 3. `drawSpaceship()`

**Purpose:** Draws the player's spaceship on the canvas.

**Logical process:**
- Sets the spaceship color to blue.
- Creates a triangular path using Canvas drawing methods.
- Uses the spaceship's current coordinates and dimensions.
- Fills the triangular shape.

```javascript
function drawSpaceship() {
    ctx.fillStyle = '#0088ff';

    ctx.beginPath();

    ctx.moveTo(
        spaceshipX + spaceshipWidth / 2,
        spaceshipY
    );

    ctx.lineTo(
        spaceshipX,
        spaceshipY + spaceshipHeight
    );

    ctx.lineTo(
        spaceshipX + spaceshipWidth,
        spaceshipY + spaceshipHeight
    );

    ctx.closePath();
    ctx.fill();
}
```

### 4. `drawEnemies()`

**Purpose:** Updates enemy positions and renders enemy spaceships.

**Logical process:**
- Removes enemies that have moved beyond the canvas.
- Iterates through the remaining enemy objects.
- Increases each enemy's vertical position.
- Draws each enemy as a gray triangle.

```javascript
function drawEnemies() {
    enemies = enemies.filter(e => e.y < canvas.height);

    for (let enemy of enemies) {
        enemy.y += enemySpeed;

        ctx.fillStyle = '#808080';

        ctx.beginPath();

        ctx.moveTo(
            enemy.x + enemyWidth / 2,
            enemy.y
        );

        ctx.lineTo(
            enemy.x,
            enemy.y + enemyHeight
        );

        ctx.lineTo(
            enemy.x + enemyWidth,
            enemy.y + enemyHeight
        );

        ctx.closePath();
        ctx.fill();
    }
}
```

### 5. `drawSpark(x, y)`

**Purpose:** Creates a visual spark effect at a specified position.

**Logical process:**
- Sets the drawing color to yellow.
- Creates a circular path.
- Uses the supplied coordinates as the circle's center.
- Draws a filled circle with a radius of 10 pixels.

```javascript
function drawSpark(x, y) {
    ctx.fillStyle = 'yellow';

    ctx.beginPath();
    ctx.arc(x, y, 10, 0, Math.PI * 2);
    ctx.fill();
}
```

### 6. `detectCollisions()`

**Purpose:** Detects collisions between the player spaceship and enemy spaceships and tracks missed enemies.

**Logical process:**
- Iterates through the enemy array.
- Checks rectangular overlap between the player and each enemy.
- Draws a spark when a collision occurs.
- Increases the score by 5 points.
- Removes the collided enemy.
- Checks whether an enemy has reached the bottom of the canvas.
- Increases the missed enemy counter.
- Activates the game-over state when the missed enemy limit is reached.

```javascript
function detectCollisions() {
    for (let i = 0; i < enemies.length; i++) {
        const enemy = enemies[i];

        if (
            spaceshipX < enemy.x + enemyWidth &&
            spaceshipX + spaceshipWidth > enemy.x &&
            spaceshipY < enemy.y + enemyHeight &&
            spaceshipY + spaceshipHeight > enemy.y
        ) {
            drawSpark(
                enemy.x + enemyWidth / 2,
                enemy.y + enemyHeight / 2
            );

            score += 5;
            scoreDisplay.innerText = 'Score: ' + score;

            enemies.splice(i, 1);
            i--;
        }

        if (enemy.y + enemyHeight >= canvas.height) {
            missedEnemies++;

            enemies.splice(i, 1);
            i--;

            if (missedEnemies >= maxMissedEnemies) {
                isGameOver = true;
            }
        }
    }
}
```

### 7. `drawGameOver()`

**Purpose:** Displays the game-over message and refresh button.

**Logical process:**
- Makes the game-over display visible.
- Makes the refresh button visible.
- Allows the player to restart the game by reloading the page.

```javascript
function drawGameOver() {
    gameOverDisplay.style.display = 'block';
    refreshButton.style.display = 'block';
}
```

### 8. `keyDownHandler(e)`

**Purpose:** Detects when the player presses a directional keyboard key.

**Logical process:**
- Checks whether the pressed key is the right arrow.
- Sets `rightPressed` to `true` when the right arrow is pressed.
- Checks whether the pressed key is the left arrow.
- Sets `leftPressed` to `true` when the left arrow is pressed.

```javascript
function keyDownHandler(e) {
    if (e.key === 'ArrowRight') {
        rightPressed = true;
    } else if (e.key === 'ArrowLeft') {
        leftPressed = true;
    }
}
```

### 9. `keyUpHandler(e)`

**Purpose:** Detects when the player releases a directional keyboard key.

**Logical process:**
- Checks which arrow key was released.
- Resets the corresponding movement flag to `false`.
- Stops continuous movement in that direction.

```javascript
function keyUpHandler(e) {
    if (e.key === 'ArrowRight') {
        rightPressed = false;
    } else if (e.key === 'ArrowLeft') {
        leftPressed = false;
    }
}
```

### 10. `gameLoop()`

**Purpose:** Controls the continuous game rendering and execution process.

**Logical process:**
- Clears the previous canvas frame.
- Checks whether the game is still active.
- Draws the player spaceship.
- Updates and draws enemy spaceships.
- Executes collision detection.
- Displays the game-over interface when the game ends.
- Updates player movement according to the directional control flags.
- Prevents the spaceship from moving outside the canvas boundaries.

```javascript
function gameLoop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    if (!isGameOver) {
        drawSpaceship();
        drawEnemies();
        detectCollisions();
    } else {
        drawGameOver();
    }

    if (
        rightPressed &&
        spaceshipX < canvas.width - spaceshipWidth
    ) {
        spaceshipX += spaceshipSpeed;
    }

    if (leftPressed && spaceshipX > 0) {
        spaceshipX -= spaceshipSpeed;
    }
}
```

### Game Configuration Variables

The game uses JavaScript variables to maintain its configuration and current state.

| Variable | Responsibility |
|---|---|
| `canvas` | References the HTML5 Canvas element |
| `ctx` | Provides the Canvas 2D rendering context |
| `spaceshipX` | Stores the player's horizontal position |
| `spaceshipY` | Stores the player's vertical position |
| `spaceshipSpeed` | Defines the player's movement speed |
| `enemyWidth` | Defines enemy spaceship width |
| `enemyHeight` | Defines enemy spaceship height |
| `enemies` | Stores the active enemy objects |
| `enemySpeed` | Defines enemy downward movement speed |
| `enemySpawnInterval` | Defines the enemy generation interval |
| `score` | Stores the player's score |
| `missedEnemies` | Counts enemies that reach the bottom |
| `maxMissedEnemies` | Defines the missed enemy limit |
| `isGameOver` | Determines whether gameplay has ended |
| `rightPressed` | Tracks right-direction input |
| `leftPressed` | Tracks left-direction input |

## Game Execution Logic

The game uses JavaScript's `setInterval()` method to execute two recurring processes.

| Process | Interval | Responsibility |
|---|---:|---|
| `gameLoop()` | 20 milliseconds | Updates and renders the game |
| `spawnEnemy()` | 1500 milliseconds | Generates new enemy spaceships |

The main game loop repeatedly clears and redraws the canvas while updating player movement, enemy positions, collision detection, and game state.

## Technologies Used

- **HTML5:** Structures the game interface and canvas element.
- **CSS3:** Provides the game layout, colors, buttons, and responsive styling.
- **JavaScript:** Controls gameplay, movement, enemy generation, scoring, and game state.
- **HTML5 Canvas API:** Renders spaceships, enemies, and visual effects.
- **Canvas 2D Context:** Provides drawing methods for shapes and graphics.
- **DOM Manipulation:** Updates the score, game-over message, and refresh button.
- **JavaScript Event Listeners:** Handle keyboard, mouse, and touchscreen interactions.

## Project Structure

```text
spaceship-fighter-game/
│
├── index.html    # HTML structure, embedded CSS, and JavaScript
└── README.md     # Project documentation
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/aminbiography/spaceship-fighter-game.git
```

### 2. Navigate to the Project Directory

```bash
cd spaceship-fighter-game
```

### 3. Run the Game

Open `index.html` in your preferred web browser.

No additional package installation, external library, or build process is required.

## Responsive Design

The game uses viewport-based dimensions and CSS positioning to adapt its interface to different screen sizes.

- Canvas width is set to 90% of the browser viewport.
- Canvas height is set to 70% of the browser viewport.
- Maximum canvas display dimensions are 600 × 450 pixels.
- On-screen directional buttons provide an alternative to keyboard controls.
- Touch event handlers support movement on touchscreen devices.

## Project Limitations

- The current implementation does not include a projectile or shooting mechanic.
- Player movement is limited to the horizontal direction.
- Enemy spaceships move downward at a fixed speed.
- The game ends after two missed enemies.
- The collision logic awards 5 points when the player spaceship overlaps an enemy.
- The game does not include multiple levels, health bars, power-ups, or persistent high scores.
- The game uses simple geometric shapes rather than external spaceship image assets.
- The game restarts by reloading the browser page.

## Potential Enhancements

- Add spaceship shooting and projectile collision detection.
- Introduce different enemy types and movement patterns.
- Add player health, shields, and lives.
- Implement increasing difficulty and multiple levels.
- Add sound effects and background music.
- Introduce power-ups and collectible items.
- Add a pause and resume feature.
- Store high scores using browser local storage.
- Improve touch controls with pointer events and continuous movement handling.
- Add animated spaceship graphics and explosion effects.

These are potential improvements and are not currently implemented features.

## Author

**Mohammad Aminul Islam**

GitHub: [aminbiography](https://github.com/aminbiography/)

## License

This project is licensed under the MIT License.

Copyright (c) 2026 Mohammad Aminul Islam

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

#SpaceshipFighterGame #SpaceshipGame #SpaceFighter #SpaceShooter #ArcadeGame #BrowserGame #JavaScriptGame #CanvasGame #HTML5Canvas #CanvasAPI #HTML5 #CSS3 #JavaScript #GameDevelopment #FrontendDevelopment #WebDevelopment #CollisionDetection #GameLoop #KeyboardControls #TouchscreenControls #EnemyGeneration #ScoreTracking #ResponsiveGame #MohammadAminulIslam

---

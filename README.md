# Flappy Dupe

A browser-based Flappy Bird clone built from scratch using HTML5 Canvas and vanilla JavaScript. Hold the button to fly, release to fall — dodge the pipes and survive as long as you can.

## How to play

- Open `flappydupe.html` in any browser
- Hold the **BUTTON** to fight gravity and fly upward
- Release to let gravity pull you down
- Dodge the green pipes — hitting one ends the game
- Your score increases every frame you stay alive

## How it works

Built entirely with the HTML5 Canvas API and plain JavaScript — no libraries or frameworks. The game loop runs on `setInterval`, handling:

- Gravity and velocity physics on the player
- Randomized pipe generation at set intervals
- Collision detection between the player and all obstacles
- Live score tracking rendered directly on the canvas

## How to run

No installation needed. Just open the file in a browser:

```bash
open flappydupe.html
```

Or drag and drop the file into any browser window.

## Built with

- HTML5 Canvas
- Vanilla JavaScript

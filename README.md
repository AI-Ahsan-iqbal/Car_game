# Turbo Dodge 🏎️

A 2D car racing game built with plain HTML, CSS and JavaScript. Weave through traffic, earn Turbo Speed and beat your high score.

No libraries, no build step, no image or audio files.

## Features

- Smooth steering with acceleration and car tilt
- Enemy cars, traffic cones and flashing barriers
- Speed and difficulty that increase over time
- **Turbo Speed** power-up with a 10-second boost
- Score and saved high score
- Start menu, pause screen, game over screen and restart
- Sound effects generated with the Web Audio API
- Orange, blue and black theme
- Scales to fit different PC window sizes

## How to Run

1. Download or clone the project.
2. Open `turbo-dodge.html` in a modern browser such as Chrome, Edge or Firefox.

## Controls

| Key | Action |
|-----|--------|
| `←` `→` or `A` `D` | Steer |
| `P` or `Esc` | Pause / resume |
| `M` | Sound on / off |
| `Enter` | Start / restart |

## Gameplay

### Scoring

| Action | Points |
|--------|--------|
| Driving | Increases with speed |
| Passing a car or obstacle | +10 |
| Near miss | +35 (instead of +10) |

### Difficulty

The level goes up every 12 seconds. Speed rises steadily and reaches its maximum after about 77 seconds, while rows of traffic become more crowded.

### Turbo Speed

1. Pass 10 enemy cars (cones and barriers don't count).
2. A lightning orb appears in an open lane. Drive into it.
3. You go 50% faster, with sharper steering, for 10 seconds.
4. Speed returns to normal and the car count starts again.

Turbo does not make you invincible. If you miss the orb, another one appears.

## How It Works

- **Rendering:** HTML5 Canvas, animated with `requestAnimationFrame` and frame-rate independent movement.
- **Fair spawning:** one "safe lane" moves at most one lane per row, so there is always a way through.
- **Collisions:** rectangle overlap with slightly forgiving hitboxes.
- **Storage:** the high score and sound setting are kept in `localStorage`.

## Project Structure

```
.
├── turbo-dodge.html   # Game markup, styles and logic
└── README.md
```

## Customization

Change these constants near the top of the script in `turbo-dodge.html`:

| Constant | Default | Meaning |
|----------|---------|---------|
| `MIN_SPEED` | 300 | Starting speed (game units per second) |
| `MAX_SPEED` | 760 | Top speed before turbo |
| `TURBO_CARS` | 10 | Cars to pass before the power-up appears |
| `TURBO_TIME` | 10 | Turbo duration in seconds |
| `TURBO_BOOST` | 1.5 | Turbo speed multiplier |

## Author

**Ali Hamza**

- Portfolio: https://ali-hamza-portfolio-beige.vercel.app/
- GitHub: https://github.com/Alihamza-786
- LinkedIn: https://www.linkedin.com/in/alihamza786/

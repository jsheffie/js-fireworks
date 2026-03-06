# Fireworks Button Page Design

## Overview
Single-file webpage with a Google Doodle-style fireworks button. Clicking the button triggers a full automated fireworks show overlaid on top of page content.

## Page Layout
- Light/white page with placeholder content (heading, subtitle, cards)
- Circular fireworks button fixed at bottom center, styled like Google's doodle button: gray circle with fireworks SVG icon
- Smaller circular **+** button to its right, only visible during the show, for adding more fireworks

## Fireworks System

### Canvas Overlay
- Full-viewport `<canvas>` with `pointer-events: none`
- `position: fixed; z-index: 9999` to layer on top of all content
- Transparent background so page content shows through

### Particle Engine
- `requestAnimationFrame` loop
- **Rockets**: launch from random x-positions at bottom, travel upward with slight wobble
- **Explosions**: at peak height, burst into 80-120 particles in spherical pattern
- **Particles**: random color, velocity, gravity, fade rate, optional trail
- **Colors**: vibrant palette (gold, red, blue, green, purple, white)

### The Show
- Scripted sequence ~8 seconds, launching 10-15 rockets with staggered timing
- Canvas auto-cleans up when show ends

## Behavior
- Button click starts the show
- Button disabled during show to prevent stacking
- **Add More button (+)** appears to the right of the main button during the show; each click launches 2 additional rockets immediately
- Add More button hides when the show ends
- Page content remains visible underneath
- After show ends, canvas clears and button re-enables

## Tech
- Vanilla HTML/CSS/JS, single file
- Canvas 2D API for rendering
- No libraries or build tools

# Fireworks Button Page Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan in batch execution mode with checkpoints.

**Goal:** Build a single-file webpage with a Google Doodle-style button that triggers an automated fireworks show over page content.

**Architecture:** Single `index.html` with embedded `<style>` and `<script>`. Canvas overlay renders fireworks via a particle engine driven by `requestAnimationFrame`. A scripted show sequence staggers rocket launches over ~8 seconds.

**Tech Stack:** Vanilla HTML, CSS, JavaScript. Canvas 2D API. No dependencies.

---

### Task 1: Page Structure and Styling

**Files:**
- Create: `index.html`

**Step 1: Create the HTML file with page content and button**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Fireworks</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: #f8f9fa;
      color: #202124;
      min-height: 100vh;
    }

    .page-content {
      max-width: 720px;
      margin: 0 auto;
      padding: 80px 24px 120px;
      text-align: center;
    }

    .page-content h1 {
      font-size: 2.5rem;
      margin-bottom: 12px;
      font-weight: 600;
    }

    .page-content .subtitle {
      font-size: 1.1rem;
      color: #5f6368;
      margin-bottom: 48px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 16px;
      text-align: left;
    }

    .card {
      background: #fff;
      border-radius: 12px;
      padding: 24px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.12);
    }

    .card h3 {
      font-size: 1rem;
      margin-bottom: 8px;
    }

    .card p {
      font-size: 0.875rem;
      color: #5f6368;
      line-height: 1.5;
    }

    /* Fireworks button */
    #fireworks-btn {
      position: fixed;
      bottom: 32px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10000;
      width: 56px;
      height: 56px;
      border-radius: 50%;
      border: none;
      background: #e8eaed;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
      transition: background 0.2s, transform 0.15s;
    }

    #fireworks-btn:hover {
      background: #dadce0;
      transform: translateX(-50%) scale(1.08);
    }

    #fireworks-btn:active {
      transform: translateX(-50%) scale(0.95);
    }

    #fireworks-btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
      transform: translateX(-50%);
    }

    #fireworks-btn svg {
      width: 28px;
      height: 28px;
      fill: #3c4043;
    }

    /* Canvas overlay */
    #fireworks-canvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 9999;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div class="page-content">
    <h1>Celebration Time</h1>
    <p class="subtitle">Press the button below to launch fireworks</p>
    <div class="cards">
      <div class="card">
        <h3>Welcome</h3>
        <p>This page demonstrates a Google Doodle-style fireworks animation using HTML5 Canvas.</p>
      </div>
      <div class="card">
        <h3>How It Works</h3>
        <p>A particle engine launches rockets that explode into colorful bursts across the screen.</p>
      </div>
      <div class="card">
        <h3>The Show</h3>
        <p>Click once for a full 8-second automated fireworks display with staggered launches.</p>
      </div>
    </div>
  </div>

  <canvas id="fireworks-canvas"></canvas>

  <button id="fireworks-btn" aria-label="Launch fireworks">
    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <!-- Fireworks/sparkler icon -->
      <path d="M12 2 L12 8 M12 8 L9 5 M12 8 L15 5" stroke="#3c4043" stroke-width="1.5" stroke-linecap="round" fill="none"/>
      <circle cx="12" cy="2" r="1" fill="#3c4043"/>
      <circle cx="9" cy="5" r="0.8" fill="#3c4043"/>
      <circle cx="15" cy="5" r="0.8" fill="#3c4043"/>
      <path d="M6 11 L3 9 M6 11 L4 13" stroke="#3c4043" stroke-width="1.2" stroke-linecap="round" fill="none"/>
      <circle cx="3" cy="9" r="0.8" fill="#3c4043"/>
      <circle cx="4" cy="13" r="0.6" fill="#3c4043"/>
      <path d="M18 11 L21 9 M18 11 L20 13" stroke="#3c4043" stroke-width="1.2" stroke-linecap="round" fill="none"/>
      <circle cx="21" cy="9" r="0.8" fill="#3c4043"/>
      <circle cx="20" cy="13" r="0.6" fill="#3c4043"/>
      <path d="M12 10 L12 22" stroke="#3c4043" stroke-width="2" stroke-linecap="round" fill="none"/>
      <path d="M9 14 L12 10 L15 14" stroke="#3c4043" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
    </svg>
  </button>

  <script>
    // === TASK 2: Particle engine goes here ===
  </script>
</body>
</html>
```

**Step 2: Open in browser to verify layout**

Run: `open index.html`
Expected: White page with heading, subtitle, 3 cards, and a circular gray button fixed at the bottom center with a fireworks icon.

**Step 3: Commit**

```bash
git init && git add index.html && git commit -m "feat: page structure with button and canvas"
```

---

### Task 2: Particle Engine — Rockets and Explosions

**Files:**
- Modify: `index.html` (replace the `<script>` block)

**Step 1: Implement the particle engine**

Replace the `<script>` tag contents with:

```javascript
(function () {
  const canvas = document.getElementById('fireworks-canvas');
  const ctx = canvas.getContext('2d');
  const btn = document.getElementById('fireworks-btn');

  function resize() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resize);
  resize();

  // Color palette
  const COLORS = [
    '#FF6B6B', '#FFD93D', '#6BCB77', '#4D96FF',
    '#9B59B6', '#FF8C42', '#FFFFFF', '#00D2FF',
    '#FF4081', '#69F0AE', '#FFD700', '#FF6EC7'
  ];

  function randomColor() {
    return COLORS[Math.floor(Math.random() * COLORS.length)];
  }

  // Particle class
  class Particle {
    constructor(x, y, color, speed, angle, gravity, fade, size) {
      this.x = x;
      this.y = y;
      this.color = color;
      this.vx = Math.cos(angle) * speed;
      this.vy = Math.sin(angle) * speed;
      this.gravity = gravity;
      this.alpha = 1;
      this.fade = fade;
      this.size = size;
      this.trail = [];
      this.maxTrail = 5;
    }

    update() {
      this.trail.push({ x: this.x, y: this.y, alpha: this.alpha });
      if (this.trail.length > this.maxTrail) this.trail.shift();

      this.vx *= 0.985;
      this.vy *= 0.985;
      this.vy += this.gravity;
      this.x += this.vx;
      this.y += this.vy;
      this.alpha -= this.fade;
    }

    draw() {
      // Draw trail
      for (let i = 0; i < this.trail.length; i++) {
        const t = this.trail[i];
        const trailAlpha = (i / this.trail.length) * this.alpha * 0.4;
        ctx.beginPath();
        ctx.arc(t.x, t.y, this.size * 0.5, 0, Math.PI * 2);
        ctx.fillStyle = this.color.replace(')', `, ${trailAlpha})`).replace('rgb', 'rgba');
        ctx.fill();
      }

      // Draw particle
      ctx.globalAlpha = Math.max(0, this.alpha);
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
      ctx.fillStyle = this.color;
      ctx.fill();
      ctx.globalAlpha = 1;
    }

    get dead() {
      return this.alpha <= 0;
    }
  }

  // Rocket class
  class Rocket {
    constructor(x) {
      this.x = x;
      this.y = canvas.height;
      this.targetY = canvas.height * (0.15 + Math.random() * 0.35);
      this.vy = -(8 + Math.random() * 4);
      this.vx = (Math.random() - 0.5) * 2;
      this.color = randomColor();
      this.size = 3;
      this.trail = [];
      this.exploded = false;
    }

    update() {
      this.trail.push({ x: this.x, y: this.y });
      if (this.trail.length > 12) this.trail.shift();

      this.x += this.vx;
      this.y += this.vy;
      this.vy += 0.05; // slight gravity on rocket

      if (this.y <= this.targetY || this.vy >= 0) {
        this.exploded = true;
      }
    }

    draw() {
      // Rocket trail
      for (let i = 0; i < this.trail.length; i++) {
        const t = this.trail[i];
        const alpha = (i / this.trail.length) * 0.6;
        ctx.beginPath();
        ctx.arc(t.x, t.y, 2, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 200, 100, ${alpha})`;
        ctx.fill();
      }

      // Rocket head
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
      ctx.fillStyle = '#fff';
      ctx.fill();
    }
  }

  // Convert hex to rgb for trail rendering
  function hexToRgb(hex) {
    const r = parseInt(hex.slice(1, 3), 16);
    const g = parseInt(hex.slice(3, 5), 16);
    const b = parseInt(hex.slice(5, 7), 16);
    return `rgb(${r}, ${g}, ${b})`;
  }

  // State
  let rockets = [];
  let particles = [];
  let animating = false;

  function explode(x, y, color) {
    const count = 80 + Math.floor(Math.random() * 40);
    const baseColor = hexToRgb(color);
    for (let i = 0; i < count; i++) {
      const angle = (Math.PI * 2 / count) * i + (Math.random() - 0.5) * 0.5;
      const speed = 2 + Math.random() * 5;
      const fade = 0.008 + Math.random() * 0.012;
      const size = 1.5 + Math.random() * 2;
      particles.push(new Particle(x, y, baseColor, speed, angle, 0.04, fade, size));
    }
  }

  function animate() {
    if (!animating && rockets.length === 0 && particles.length === 0) {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      btn.disabled = false;
      return;
    }

    requestAnimationFrame(animate);

    // Semi-transparent clear for motion blur effect
    ctx.fillStyle = 'rgba(0, 0, 0, 0.15)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    // Update and draw rockets
    for (let i = rockets.length - 1; i >= 0; i--) {
      const r = rockets[i];
      r.update();
      r.draw();
      if (r.exploded) {
        explode(r.x, r.y, r.color);
        rockets.splice(i, 1);
      }
    }

    // Update and draw particles
    for (let i = particles.length - 1; i >= 0; i--) {
      const p = particles[i];
      p.update();
      p.draw();
      if (p.dead) {
        particles.splice(i, 1);
      }
    }
  }

  function launchShow() {
    btn.disabled = true;
    animating = true;
    rockets = [];
    particles = [];

    // Schedule 12 rockets over ~8 seconds
    const schedule = [];
    const rocketCount = 12;
    for (let i = 0; i < rocketCount; i++) {
      // Cluster launches: some close together, some spread out
      const time = (i / rocketCount) * 7000 + Math.random() * 800;
      schedule.push(time);
    }
    // Sort so they launch in order
    schedule.sort((a, b) => a - b);

    // Add a finale burst at the end
    for (let i = 0; i < 5; i++) {
      schedule.push(6500 + Math.random() * 300);
    }

    schedule.forEach((time) => {
      setTimeout(() => {
        const x = canvas.width * (0.15 + Math.random() * 0.7);
        rockets.push(new Rocket(x));
      }, time);
    });

    // End the show after all rockets have had time to explode and fade
    setTimeout(() => {
      animating = false;
    }, 10000);

    animate();
  }

  btn.addEventListener('click', launchShow);
})();
```

**Step 2: Open in browser and test**

Run: `open index.html`
Expected: Click the fireworks button. A dark overlay fades in with motion blur. 12+ rockets launch upward and explode into colorful particle bursts over ~8 seconds. After the show, the canvas clears and the button re-enables.

**Step 3: Commit**

```bash
git add index.html && git commit -m "feat: add particle engine with rockets, explosions, and show sequence"
```

---

### Task 3: Polish and Final Tuning

**Files:**
- Modify: `index.html`

**Step 1: Test edge cases**

- Resize the browser window during the show — canvas should resize correctly
- Rapidly click the button — should not launch multiple shows
- Test on mobile viewport (Chrome DevTools device mode)

**Step 2: Tune if needed**

Potential adjustments:
- Adjust `targetY` range if rockets explode too high/low
- Adjust `fade` rate if particles disappear too fast/slow
- Adjust rocket count or timing if the show feels too sparse/dense

**Step 3: Final commit**

```bash
git add index.html && git commit -m "feat: polish fireworks animation"
```

---

Plan complete and saved. **Two execution options:**

1. **Subagent-Driven (this session)** — I dispatch fresh subagent per task, review between tasks, fast iteration
2. **Parallel Session (separate)** — Open new session with executing-plans, batch execution with checkpoints

Which approach?
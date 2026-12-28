
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Jackal Puchka: Cheesy Vault Siege — Chaat Puchka</title>
  <style>
    :root {
      --espresso: #140f0c;
      --charcoal: #1e1713;
      --panel: rgba(24, 18, 15, 0.88);
      --cream: #fff8eb;
      --cream-muted: #c8baa6;
      --orange: #F26522;
      --green: #4CAF50;
      --gold: #FFCA28;
      --crimson: #EF4444;
      --border: rgba(255, 248, 235, 0.16);
      --ink: #120d0a;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      background: var(--espresso);
      color: var(--cream);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    #gameCanvas {
      display: block;
      width: 100vw;
      height: 100vh;
      touch-action: none;
    }

    /* Compact Top HUD (~46px) */
    .hud-top {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 46px;
      padding: 0 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: rgba(18, 13, 10, 0.9);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      z-index: 20;
    }

    .brand-wrap {
      display: flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .brand-text {
      font-weight: 900;
      font-size: 14px;
      letter-spacing: -0.01em;
    }

    .hud-pills {
      display: flex;
      align-items: center;
      gap: 5px;
      overflow-x: auto;
      scrollbar-width: none;
    }
    .hud-pills::-webkit-scrollbar { display: none; }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      height: 28px;
      padding: 0 8px;
      border-radius: 999px;
      background: rgba(255, 248, 235, 0.08);
      border: 1px solid var(--border);
      font-size: 11px;
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }

    .eta-pill {
      cursor: pointer;
      border-color: rgba(242, 101, 34, 0.55);
      color: var(--gold);
    }

    .eta-input {
      width: 48px;
      background: #0e0a08;
      color: var(--gold);
      border: 1px solid var(--orange);
      border-radius: 5px;
      padding: 1px 4px;
      font-size: 11px;
      font-weight: 800;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      text-align: center;
      outline: none;
    }

    .hud-btn {
      height: 28px;
      padding: 0 9px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(255, 248, 235, 0.1);
      color: var(--cream);
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
      white-space: nowrap;
      transition: transform 80ms ease, background 120ms ease;
    }
    .hud-btn:active { transform: scale(0.95); }
    .hud-btn-orange { background: var(--orange); color: #140f0c; border-color: transparent; }
    .hud-btn-green { background: var(--green); color: #0b1a0c; border-color: transparent; }

    /* Floating HP & XP card */
    .status-float {
      position: fixed;
      top: 54px;
      left: 10px;
      width: 210px;
      padding: 8px 10px;
      border-radius: 12px;
      background: var(--panel);
      border: 1px solid var(--border);
      backdrop-filter: blur(6px);
      z-index: 15;
      pointer-events: none;
    }

    .bar-row {
      display: flex;
      justify-content: space-between;
      font-size: 10px;
      font-weight: 800;
      margin-bottom: 3px;
      color: var(--cream-muted);
    }

    .bar-track {
      width: 100%;
      height: 7px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.12);
      overflow: hidden;
      margin-bottom: 6px;
    }
    .bar-track:last-child { margin-bottom: 0; }
    .bar-fill { height: 100%; transition: width 120ms ease; }

    /* Boss HP Banner */
    .boss-bar-wrap {
      position: fixed;
      top: 54px;
      left: 50%;
      transform: translateX(-50%);
      width: min(420px, calc(100vw - 240px));
      min-width: 180px;
      padding: 6px 10px;
      border-radius: 12px;
      background: rgba(40, 12, 12, 0.92);
      border: 1.5px solid var(--crimson);
      display: none;
      z-index: 16;
      pointer-events: none;
    }
    .boss-bar-wrap.show { display: block; }

    /* Toast Callout */
    .toast {
      position: fixed;
      top: 108px;
      left: 50%;
      transform: translateX(-50%);
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(20, 15, 12, 0.9);
      border: 1.5px solid var(--gold);
      color: var(--gold);
      font-size: 12px;
      font-weight: 900;
      opacity: 0;
      transition: opacity 200ms ease;
      pointer-events: none;
      z-index: 18;
      white-space: nowrap;
    }
    .toast.show { opacity: 1; }

    /* Bottom 6-Ability Dock */
    .ability-dock {
      position: fixed;
      bottom: 10px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 6px;
      padding: 6px 8px;
      border-radius: 16px;
      background: rgba(18, 13, 10, 0.88);
      border: 1px solid var(--border);
      backdrop-filter: blur(8px);
      z-index: 20;
      max-width: calc(100vw - 16px);
      overflow-x: auto;
    }

    .ability-slot {
      position: relative;
      width: 54px;
      height: 54px;
      flex-shrink: 0;
      border-radius: 12px;
      border: 1.5px solid var(--border);
      background: rgba(255, 248, 235, 0.08);
      color: var(--cream);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 2px;
      overflow: hidden;
      transition: transform 80ms ease, border-color 120ms ease;
    }
    .ability-slot:active { transform: scale(0.92); }
    .ability-slot.ready { border-color: rgba(76, 175, 80, 0.65); }
    .ability-slot.locked { opacity: 0.45; }

    .ab-key {
      position: absolute;
      top: 2px;
      left: 4px;
      font-size: 9px;
      font-weight: 900;
      color: var(--gold);
    }
    .ab-lv {
      position: absolute;
      top: 2px;
      right: 4px;
      font-size: 9px;
      font-weight: 900;
      color: #a7f3d0;
    }
    .ab-icon { font-size: 19px; line-height: 1; }
    .ab-name { font-size: 8px; font-weight: 800; margin-top: 2px; color: var(--cream-muted); }

    .ab-auto {
      position: absolute;
      bottom: 2px;
      right: 3px;
      font-size: 7px;
      font-weight: 900;
      letter-spacing: 0.04em;
      padding: 0 3px;
      border-radius: 3px;
      background: rgba(76, 175, 80, 0.9);
      color: #061407;
      line-height: 1.25;
      pointer-events: none;
    }

    .ab-cd {
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.68);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      font-weight: 900;
      color: var(--cream);
      pointer-events: none;
      transition: height 80ms linear;
    }

    /* Overlays */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(12, 8, 6, 0.84);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 40;
    }
    .overlay.show { display: flex; }

    .card {
      width: 100%;
      max-width: 520px;
      background: var(--cream);
      color: var(--ink);
      border: 3px solid var(--ink);
      border-radius: 22px;
      padding: 20px;
      box-shadow: 0 12px 0 rgba(0, 0, 0, 0.55);
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .kicker {
      display: inline-block;
      align-self: flex-start;
      padding: 3px 10px;
      border-radius: 999px;
      background: var(--orange);
      color: var(--ink);
      font-size: 10px;
      font-weight: 900;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      border: 1.5px solid var(--ink);
    }

    .card h1, .card h2 {
      margin: 0;
      font-size: clamp(22px, 3vw, 28px);
      font-weight: 900;
      line-height: 1.1;
    }

    .card p {
      margin: 0;
      font-size: 13.5px;
      line-height: 1.48;
      font-weight: 600;
      color: #3d2e24;
    }

    .dur-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
      font-size: 12px;
      font-weight: 800;
    }
    .dur-btn {
      padding: 6px 11px;
      border-radius: 10px;
      border: 2px solid var(--ink);
      background: #fffdf8;
      color: var(--ink);
      font-weight: 900;
      cursor: pointer;
    }
    .dur-btn.active {
      background: var(--green);
      color: #071908;
    }

    .play-cta {
      padding: 12px 20px;
      border-radius: 14px;
      border: 2.5px solid var(--ink);
      background: var(--orange);
      color: var(--ink);
      font-size: 16px;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 4px 0 var(--ink);
    }
    .play-cta:active {
      transform: translateY(2px);
      box-shadow: 0 2px 0 var(--ink);
    }

    /* Draft Cards */
    .draft-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }
    @media (max-width: 560px) {
      .draft-grid { grid-template-columns: 1fr; }
      .status-float { width: 165px; }
      .boss-bar-wrap { display: none !important; }
    }
    .draft-card {
      text-align: left;
      padding: 10px;
      border-radius: 14px;
      border: 2px solid var(--ink);
      background: #fffdf8;
      cursor: pointer;
      box-shadow: 0 3px 0 var(--ink);
    }
    .draft-card:active { transform: translateY(2px); box-shadow: 0 1px 0 var(--ink); }
    .draft-title { font-size: 13px; font-weight: 900; margin-top: 4px; }
    .draft-desc { font-size: 11px; color: #574437; margin-top: 3px; font-weight: 600; }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }
    .stat-box {
      padding: 8px 10px;
      border-radius: 12px;
      background: #fffdf8;
      border: 2px solid var(--ink);
    }
    .stat-k { font-size: 10px; font-weight: 800; color: #675243; text-transform: uppercase; }
    .stat-v { font-size: 18px; font-weight: 900; font-variant-numeric: tabular-nums; }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>

  <!-- Compact Top HUD -->
  <header class="hud-top">
    <div class="brand-wrap">
      <!-- Embedded SVG Chaat Puchka Logo -->
      <svg width="34" height="30" viewBox="0 0 88 76" fill="none" aria-label="Chaat Puchka">
        <path d="M18 44C9 44 4 38 5.5 30C6.5 24 11.5 20 17 19.5C17.5 10 25 4 35 4C43 4 49.5 8.5 52 15C58.5 15 64.5 20 65.2 27C66 34.5 61 41 53.8 42.8L51.8 56H20.5L18 44Z" fill="#4CAF50" stroke="#140f0c" stroke-width="4" stroke-linejoin="round"/>
        <path d="M21 45H52M27 46.5L28 55M36.5 46.5V55M46 46.5L45 55" stroke="#140f0c" stroke-width="2.6" stroke-linecap="round"/>
        <circle cx="44" cy="57" r="15" fill="#fff8eb" stroke="#140f0c" stroke-width="3.2"/>
        <text x="44" y="64" text-anchor="middle" font-family="Georgia, serif" font-weight="900" font-size="22" fill="#F26522" stroke="#140f0c" stroke-width="0.9">C</text>
      </svg>
      <span class="brand-text"><span style="color:var(--orange)">C</span><span style="color:var(--green)">haat Puchka</span></span>
    </div>

    <div class="hud-pills">
      <div class="pill eta-pill" id="etaPill" title="Click to edit Kitchen Order ETA">
        <span>ETA</span>
        <span id="etaDisplay">08:00</span>
        <input id="etaInput" class="eta-input" type="text" value="08:00" style="display:none;" aria-label="Edit Kitchen Order ETA" />
      </div>
      <div class="pill" style="color:var(--gold);">Siege <span id="siegeClock">07:00</span></div>
      <div class="pill">Kills <span id="killsVal">0</span></div>
      <div class="pill">Score <span id="scoreVal">0</span></div>
      <button id="audioBtn" type="button" class="hud-btn">SFX ON</button>
      <button id="skipBossBtn" type="button" class="hud-btn hud-btn-orange">Skip to Boss</button>
      <button id="pauseBtn" type="button" class="hud-btn">Pause</button>
      <button id="restartBtn" type="button" class="hud-btn hud-btn-green">Restart</button>
    </div>
  </header>

  <!-- Floating HP / XP Card -->
  <div class="status-float">
    <div class="bar-row"><span>HP</span><span id="hpText">100 / 100</span></div>
    <div class="bar-track"><div id="hpFill" class="bar-fill" style="background:linear-gradient(90deg,#ef4444,#F26522);width:100%;"></div></div>
    <div class="bar-row"><span id="lvText">LV 1</span><span id="xpText">0 / 25 XP</span></div>
    <div class="bar-track"><div id="xpFill" class="bar-fill" style="background:linear-gradient(90deg,#4CAF50,#FFCA28);width:0%;"></div></div>
  </div>

  <!-- Boss HP Banner -->
  <div id="bossBanner" class="boss-bar-wrap">
    <div class="bar-row" style="color:#fecaca;"><span>FOOD INSPECTOR / HEALTH COACH</span><span id="bossHpText">1600</span></div>
    <div class="bar-track" style="height:9px;"><div id="bossHpFill" class="bar-fill" style="background:linear-gradient(90deg,#ef4444,#FFCA28);width:100%;"></div></div>
  </div>

  <!-- Callout Toast -->
  <div id="toast" class="toast"></div>

  <!-- Bottom 6-Ability Dock -->
  <nav id="abilityDock" class="ability-dock" aria-label="Cheesy Powers"></nav>

  <!-- Story Intro Overlay -->
  <div id="introOverlay" class="overlay show">
    <div class="card">
      <span class="kicker">Chaat Puchka • Break. Taste. Smile</span>
      <h1>Jackal Puchka: Cheesy Vault Siege</h1>
      <p>
        You are the <strong>Ultimate Chaat</strong>. The cheesy food storage vault has been captured by the
        <strong>Health Coach / Food Inspector</strong>. Collect illustrated Pizza, Chaat, Burger &amp; Pasta fragments,
        upgrade your 6 cheesy powers, survive escalating waves of angry diet zombies, and defeat the Food Inspector
        to restore the <strong>Vault Key</strong>.
      </p>
      <div class="dur-row">
        <span>Siege Duration:</span>
        <button type="button" data-dur="300" class="dur-btn">5 min</button>
        <button type="button" data-dur="420" class="dur-btn active">7 min</button>
        <button type="button" data-dur="480" class="dur-btn">8 min</button>
        <button type="button" data-dur="600" class="dur-btn">10 min</button>
      </div>
      <button id="playNowBtn" type="button" class="play-cta">PLAY NOW</button>
      <div style="font-size:11px;color:#675243;font-weight:700;text-align:center;">
        Move: WASD / Arrows / Touch Joystick • Dash: Space • Powers: 100% AUTO once unlocked
      </div>
    </div>
  </div>

  <!-- Upgrade Draft Overlay (Level Up) -->
  <div id="draftOverlay" class="overlay">
    <div class="card">
      <span class="kicker">Level Up! Choose 1 Upgrade</span>
      <h2>Cheesy Power Draft</h2>
      <div id="draftGrid" class="draft-grid"></div>
    </div>
  </div>

  <!-- Pause Overlay -->
  <div id="pauseOverlay" class="overlay">
    <div class="card">
      <span class="kicker">Paused</span>
      <h2>Kitchen Timeout</h2>
      <p>Resume the siege, jump straight to the Food Inspector boss, or restart fresh.</p>
      <div style="display:flex;gap:8px;flex-wrap:wrap;">
        <button id="resumeBtn" type="button" class="play-cta" style="padding:10px 16px;font-size:14px;">Resume</button>
        <button id="pauseBossBtn" type="button" class="dur-btn">Skip to Boss</button>
        <button id="pauseRestartBtn" type="button" class="dur-btn">Restart</button>
      </div>
    </div>
  </div>

  <!-- Victory / Defeat Overlay -->
  <div id="endOverlay" class="overlay">
    <div class="card">
      <span id="endKicker" class="kicker">Vault Key Restored!</span>
      <h2 id="endTitle">Victory!</h2>
      <p id="endSub">The Food Inspector is defeated and the cheesy food vault is open again.</p>
      <div class="stats-grid">
        <div class="stat-box"><div class="stat-k">Score</div><div id="stScore" class="stat-v">0</div></div>
        <div class="stat-box"><div class="stat-k">Best Score</div><div id="stBest" class="stat-v">0</div></div>
        <div class="stat-box"><div class="stat-k">Kills</div><div id="stKills" class="stat-v">0</div></div>
        <div class="stat-box"><div class="stat-k">Fragments</div><div id="stFrags" class="stat-v">0</div></div>
      </div>
      <button id="replayBtn" type="button" class="play-cta">Play Again</button>
    </div>
  </div>

  <script>
    (() => {
      'use strict';

      // =====================================================
      // WEB AUDIO API SOUND EFFECTS (Zero external files)
      // =====================================================
      const SFX = (() => {
        let ctx = null;
        let muted = false;
        function ensure() {
          if (muted) return null;
          if (!ctx) {
            const AC = window.AudioContext || window.webkitAudioContext;
            if (AC) ctx = new AC();
          }
          if (ctx && ctx.state === 'suspended') ctx.resume().catch(() => {});
          return ctx;
        }
        function tone(freq, type, dur, vol, delay = 0, slide = null) {
          const c = ensure();
          if (!c) return;
          try {
            const t = c.currentTime + delay;
            const osc = c.createOscillator();
            const g = c.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, t);
            if (slide) osc.frequency.exponentialRampToValueAtTime(slide, t + dur);
            g.gain.setValueAtTime(0.0008, t);
            g.gain.exponentialRampToValueAtTime(vol, t + 0.01);
            g.gain.exponentialRampToValueAtTime(0.0004, t + dur);
            osc.connect(g);
            g.connect(c.destination);
            osc.start(t);
            osc.stop(t + dur + 0.02);
          } catch (_) {}
        }
        return {
          pop() { tone(520, 'triangle', 0.08, 0.09, 0, 840); },
          chime() { tone(740, 'sine', 0.09, 0.08, 0, 1080); },
          hit() { tone(190, 'sawtooth', 0.12, 0.08, 0, 95); },
          slam() { tone(140, 'triangle', 0.22, 0.14, 0, 52); },
          levelUp() {
            tone(523.25, 'triangle', 0.14, 0.11, 0);
            tone(659.25, 'triangle', 0.14, 0.11, 0.08);
            tone(783.99, 'sine', 0.24, 0.12, 0.16);
          },
          bossAlert() {
            tone(220, 'sawtooth', 0.2, 0.11, 0);
            tone(165, 'sawtooth', 0.28, 0.12, 0.22);
          },
          win() {
            tone(523.25, 'triangle', 0.14, 0.12, 0);
            tone(659.25, 'triangle', 0.14, 0.12, 0.1);
            tone(783.99, 'triangle', 0.16, 0.12, 0.2);
            tone(1046.5, 'sine', 0.35, 0.14, 0.3);
          },
          toggle() { muted = !muted; return !muted; },
          isOn() { return !muted; }
        };
      })();

      // =====================================================
      // CONSTANTS & ABILITIES
      // =====================================================
      const BEST_KEY = 'jp_cheesy_vault_best_v2';
      const CHUNK_SIZE = 320;

      const ABILITIES = [
        { id: 'orbit', key: '1', name: 'Orbit', title: 'Cheese Orbit Blades', icon: '🍕', desc: 'Spinning pizza wedges slice enemies.', baseCd: 0, auto: true },
        { id: 'shockwave', key: '2', name: 'Wave', title: 'Chaat Shockwave', icon: '🍲', desc: 'Expanding orange-green tangy splash ring.', baseCd: 4.5 },
        { id: 'slam', key: '3', name: 'Slam', title: 'Burger Slam', icon: '🍔', desc: 'Heavy knockback impact around you.', baseCd: 5.5 },
        { id: 'pasta', key: '4', name: 'Pasta', title: 'Pasta Barrage', icon: '🍝', desc: 'Homing cheesy pasta projectiles.', baseCd: 3.8 },
        { id: 'magnet', key: '5', name: 'Magnet', title: 'Masala Magnet Nova', icon: '🧲', desc: 'Pulls all nearby fragments & blasts foes.', baseCd: 8.0 },
        { id: 'meteor', key: '6', name: 'Meteor', title: 'Paneer Meteor Rain', icon: '☄️', desc: 'Drops cheesy meteors on enemy clusters.', baseCd: 9.0 }
      ];

      const FRAG_TYPES = [
        { id: 'pizza', label: 'Pizza', color: '#F26522', xp: 8, score: 45 },
        { id: 'chaat', label: 'Chaat', color: '#4CAF50', xp: 7, score: 40 },
        { id: 'burger', label: 'Burger', color: '#FFCA28', xp: 9, score: 50 },
        { id: 'pasta', label: 'Pasta', color: '#EF4444', xp: 8, score: 45 }
      ];

      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      let vw = Math.max(320, window.innerWidth || 1280);
      let vh = Math.max(320, window.innerHeight || 720);

      function resize() {
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        vw = Math.max(320, window.innerWidth || 1280);
        vh = Math.max(320, window.innerHeight || 720);
        canvas.width = Math.round(vw * dpr);
        canvas.height = Math.round(vh * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }

      // Deterministic hash for infinite chunks
      function hash2(x, y) {
        let n = Math.sin(x * 127.1 + y * 311.7) * 43758.5453123;
        return n - Math.floor(n);
      }

      // =====================================================
      // GAME STATE
      // =====================================================
      const state = {
        phase: 'intro', // 'intro' | 'playing' | 'draft' | 'paused' | 'victory' | 'defeat'
        siegeDuration: 420,
        siegeLeft: 420,
        kills: 0,
        score: 0,
        bestScore: 0,
        fragsCollected: 0,
        level: 1,
        xp: 0,
        xpNeed: 25,
        shake: 0,
        toastTimer: 0,
        orbitAngle: 0,
        autoPastaCd: 0.9,
        spawnFragCd: 0.4,
        spawnEnemyCd: 0.8,
        // Editable Kitchen Order ETA (08:00 default)
        etaSec: 8 * 60,
        etaRunning: true,
        etaDone: false,
        player: {
          x: 0, y: 0, vx: 0, vy: 0, r: 22,
          hp: 100, maxHp: 100,
          aim: 0, bob: 0, invuln: 0, dashCd: 0, dashTimer: 0, magnetPulse: 0
        },
        abLv: { orbit: 1, shockwave: 1, slam: 1, pasta: 1, magnet: 0, meteor: 0 },
        abCd: { orbit: 0, shockwave: 0, slam: 0, pasta: 0, magnet: 0, meteor: 0 },
        fragments: [],
        enemies: [],
        projectiles: [],
        rings: [],
        meteors: [],
        particles: [],
        popups: [],
        boss: null,
        vaultKey: null
      };

      try { state.bestScore = Number(localStorage.getItem(BEST_KEY) || 0) || 0; } catch (_) {}

      // =====================================================
      // INPUT (WASD/Arrows + Space Dash + 1-6 + Touch Joystick)
      // =====================================================
      const keys = {};
      const joy = { active: false, id: null, sx: 0, sy: 0, dx: 0, dy: 0 };

      window.addEventListener('keydown', (e) => {
        keys[e.code] = true;
        if (state.phase === 'playing') {
          if (e.code === 'Space') { e.preventDefault(); triggerDash(); }
          if (e.code === 'Escape') setPhase('paused');
        } else if (state.phase === 'paused' && e.code === 'Escape') {
          setPhase('playing');
        } else if (state.phase === 'draft') {
          const cards = document.querySelectorAll('.draft-card');
          if (e.key === '1' && cards[0]) cards[0].click();
          if (e.key === '2' && cards[1]) cards[1].click();
          if (e.key === '3' && cards[2]) cards[2].click();
        }
      });
      window.addEventListener('keyup', (e) => { keys[e.code] = false; });

      canvas.addEventListener('pointerdown', (e) => {
        if (state.phase !== 'playing') return;
        joy.active = true;
        joy.id = e.pointerId;
        joy.sx = e.clientX;
        joy.sy = e.clientY;
        joy.dx = 0;
        joy.dy = 0;
      });
      window.addEventListener('pointermove', (e) => {
        if (joy.active && e.pointerId === joy.id) {
          const maxR = 54;
          const rx = e.clientX - joy.sx;
          const ry = e.clientY - joy.sy;
          const d = Math.hypot(rx, ry);
          if (d > 1) {
            const clamped = Math.min(maxR, d);
            joy.dx = (rx / d) * (clamped / maxR);
            joy.dy = (ry / d) * (clamped / maxR);
          }
        }
      });
      window.addEventListener('pointerup', (e) => {
        if (e.pointerId === joy.id) {
          joy.active = false;
          joy.dx = 0;
          joy.dy = 0;
        }
      });

      // =====================================================
      // HELPERS & UI
      // =====================================================
      function formatMMSS(sec) {
        const s = Math.max(0, Math.ceil(sec));
        return `${String(Math.floor(s / 60)).padStart(2, '0')}:${String(s % 60).padStart(2, '0')}`;
      }

      function showToast(msg) {
        const el = document.getElementById('toast');
        el.textContent = msg;
        el.classList.add('show');
        state.toastTimer = 2.4;
      }

      function addPopup(x, y, text, color) {
        state.popups.push({ x, y, text, color, life: 1 });
      }

      function addParticles(x, y, color, count = 10) {
        for (let i = 0; i < count; i++) {
          const a = (Math.PI * 2 * i) / count + Math.random() * 0.4;
          const sp = 55 + Math.random() * 140;
          state.particles.push({ x, y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, color, r: 2.5 + Math.random() * 3, life: 0.6 + Math.random() * 0.35 });
        }
      }

      function setPhase(next) {
        state.phase = next;
        document.getElementById('introOverlay').classList.toggle('show', next === 'intro');
        document.getElementById('draftOverlay').classList.toggle('show', next === 'draft');
        document.getElementById('pauseOverlay').classList.toggle('show', next === 'paused');
        document.getElementById('endOverlay').classList.toggle('show', next === 'victory' || next === 'defeat');
      }

      function renderDock() {
        const dock = document.getElementById('abilityDock');
        dock.innerHTML = ABILITIES.map((ab) => {
          const lv = state.abLv[ab.id];
          const cd = state.abCd[ab.id];
          const maxCd = ab.id === 'orbit' ? 1 : Math.max(1.2, ab.baseCd * (1 - (Math.max(1, lv) - 1) * 0.1));
          const cdPct = (cd > 0 && lv > 0) ? Math.min(100, (cd / maxCd) * 100) : 0;
          const cls = lv === 0 ? 'locked' : cd <= 0 ? 'ready' : '';
          return `
            <div class="ability-slot ${cls}" title="${ab.title}: ${ab.desc} (Auto-cast)">
              <span class="ab-key">${ab.key}</span>
              <span class="ab-lv">${lv > 0 ? 'L' + lv : ''}</span>
              <span class="ab-icon">${ab.icon}</span>
              <span class="ab-name">${ab.name}</span>
              ${lv > 0 ? `<span class="ab-auto">AUTO</span>` : ''}
              ${cd > 0 && lv > 0 ? `<div class="ab-cd" style="height:${cdPct}%;">${cd.toFixed(1)}</div>` : ''}
            </div>
          `;
        }).join('');
      }

      function syncHud() {
        document.getElementById('siegeClock').textContent = formatMMSS(state.siegeLeft);
        document.getElementById('killsVal').textContent = state.kills;
        document.getElementById('scoreVal').textContent = state.score;
        document.getElementById('hpText').textContent = `${Math.max(0, Math.ceil(state.player.hp))} / ${state.player.maxHp}`;
        document.getElementById('hpFill').style.width = `${Math.max(0, (state.player.hp / state.player.maxHp) * 100)}%`;
        document.getElementById('lvText').textContent = `LV ${state.level}`;
        document.getElementById('xpText').textContent = `${Math.floor(state.xp)} / ${state.xpNeed} XP`;
        document.getElementById('xpFill').style.width = `${Math.min(100, (state.xp / state.xpNeed) * 100)}%`;

        const bb = document.getElementById('bossBanner');
        if (state.boss) {
          bb.classList.add('show');
          document.getElementById('bossHpText').textContent = `${Math.max(0, Math.ceil(state.boss.hp))}`;
          document.getElementById('bossHpFill').style.width = `${Math.max(0, (state.boss.hp / state.boss.maxHp) * 100)}%`;
        } else {
          bb.classList.remove('show');
        }
        renderDock();
      }

      // =====================================================
      // GAMEPLAY: RESET, SPAWN, ABILITIES, DRAFT, BOSS
      // =====================================================
      function startNewGame(durSec) {
        state.siegeDuration = durSec || state.siegeDuration;
        state.siegeLeft = state.siegeDuration;
        state.kills = 0;
        state.score = 0;
        state.fragsCollected = 0;
        state.level = 1;
        state.xp = 0;
        state.xpNeed = 25;
        state.shake = 0;
        state.player = {
          x: 0, y: 0, vx: 0, vy: 0, r: 22,
          hp: 100, maxHp: 100,
          aim: 0, bob: 0, invuln: 0, dashCd: 0, dashTimer: 0, magnetPulse: 0
        };
        state.abLv = { orbit: 1, shockwave: 1, slam: 1, pasta: 1, magnet: 0, meteor: 0 };
        state.abCd = { orbit: 0, shockwave: 0, slam: 0, pasta: 0, magnet: 0, meteor: 0 };
        state.fragments = [];
        state.enemies = [];
        state.projectiles = [];
        state.rings = [];
        state.meteors = [];
        state.particles = [];
        state.popups = [];
        state.boss = null;
        state.vaultKey = null;

        for (let i = 0; i < 16; i++) spawnFragment();
        for (let i = 0; i < 6; i++) spawnEnemy();
        showToast('Collect cheesy fragments & unlock powers!');
        syncHud();
        setPhase('playing');
      }

      function spawnFragment() {
        const ang = Math.random() * Math.PI * 2;
        const dist = 160 + Math.random() * Math.max(vw, vh) * 0.58;
        const def = FRAG_TYPES[Math.floor(Math.random() * FRAG_TYPES.length)];
        state.fragments.push({
          ...def,
          x: state.player.x + Math.cos(ang) * dist,
          y: state.player.y + Math.sin(ang) * dist,
          r: 14,
          bob: Math.random() * Math.PI * 2
        });
      }

      function spawnEnemy() {
        const kinds = [
          { name: 'Broccoli', hp: 36, speed: 78, r: 20, dmg: 9 },
          { name: 'Kale', hp: 26, speed: 108, r: 17, dmg: 8 },
          { name: 'Salad', hp: 48, speed: 66, r: 22, dmg: 11 },
          { name: 'Celery', hp: 24, speed: 122, r: 16, dmg: 7 }
        ];
        const def = kinds[Math.floor(Math.random() * kinds.length)];
        const ang = Math.random() * Math.PI * 2;
        const dist = Math.hypot(vw, vh) * 0.58 + 70;
        const waveScale = 1 + Math.min(2.2, (state.level - 1) * 0.16);
        state.enemies.push({
          ...def,
          x: state.player.x + Math.cos(ang) * dist,
          y: state.player.y + Math.sin(ang) * dist,
          hp: def.hp * waveScale,
          maxHp: def.hp * waveScale,
          hitFlash: 0
        });
      }

      function summonBoss() {
        if (state.boss) return;
        const ang = Math.random() * Math.PI * 2;
        state.boss = {
          x: state.player.x + Math.cos(ang) * 380,
          y: state.player.y + Math.sin(ang) * 260,
          r: 44,
          hp: 1600,
          maxHp: 1600,
          speed: 92,
          attackCd: 2.2,
          telegraph: null, // { type: 'slam'|'charge', x, y, r, t, maxT }
          chargeVx: 0,
          chargeVy: 0,
          chargeTimer: 0,
          hitFlash: 0
        };
        SFX.bossAlert();
        state.shake = 14;
        showToast('ALERT: Food Inspector has entered the vault!');
        syncHud();
      }

      function triggerDash() {
        const p = state.player;
        if (p.dashCd > 0) return;
        p.dashCd = 1.6;
        p.dashTimer = 0.18;
        p.invuln = Math.max(p.invuln, 0.25);
        SFX.pop();
        addParticles(p.x, p.y, '#FFCA28', 10);
      }

      function dealDamage(enemy, dmg, color = '#FFCA28') {
        enemy.hp -= dmg;
        enemy.hitFlash = 0.12;
        addPopup(enemy.x, enemy.y - enemy.r - 4, `${Math.round(dmg)}`, color);
      }

      function damageBoss(dmg) {
        const b = state.boss;
        if (!b) return;
        b.hp -= dmg;
        b.hitFlash = 0.12;
        state.score += Math.round(dmg * 0.5);
        addPopup(b.x, b.y - b.r - 10, `${Math.round(dmg)}`, '#F26522');
        if (b.hp <= 0 && !state.vaultKey) {
          state.vaultKey = { x: b.x, y: b.y, r: 24, bob: 0 };
          addParticles(b.x, b.y, '#FFCA28', 36);
          state.shake = 20;
          state.boss = null;
          SFX.win();
          showToast('Vault Key dropped! Grab it to restore the vault!');
        }
      }

      function castAbility(id) {
        if (state.phase !== 'playing') return;
        const lv = state.abLv[id];
        if (!lv || lv <= 0) { showToast('Level up to unlock this power!'); return; }
        if (state.abCd[id] > 0) return;
        const def = ABILITIES.find((a) => a.id === id);
        const p = state.player;

        if (id === 'orbit') {
          state.orbitAngle += 1.2;
          SFX.pop();
          return;
        }
        state.abCd[id] = Math.max(1.2, def.baseCd * (1 - (lv - 1) * 0.1));

        if (id === 'shockwave') {
          const maxR = 135 + lv * 32;
          const dmg = 38 + lv * 18;
          state.rings.push({ x: p.x, y: p.y, r: 18, maxR, color: '#4CAF50', life: 0.45 });
          state.rings.push({ x: p.x, y: p.y, r: 8, maxR: maxR * 0.85, color: '#F26522', life: 0.45 });
          SFX.slam();
          for (const e of state.enemies) {
            if (Math.hypot(e.x - p.x, e.y - p.y) < maxR + e.r) dealDamage(e, dmg, '#4CAF50');
          }
          if (state.boss && Math.hypot(state.boss.x - p.x, state.boss.y - p.y) < maxR + state.boss.r) damageBoss(dmg * 1.15);
        } else if (id === 'slam') {
          const maxR = 155 + lv * 28;
          const dmg = 52 + lv * 22;
          state.shake = 12;
          state.rings.push({ x: p.x, y: p.y, r: 22, maxR, color: '#FFCA28', life: 0.42 });
          SFX.slam();
          for (const e of state.enemies) {
            const d = Math.hypot(e.x - p.x, e.y - p.y) || 1;
            if (d < maxR + e.r) {
              dealDamage(e, dmg, '#FFCA28');
              e.x += ((e.x - p.x) / d) * 65;
              e.y += ((e.y - p.y) / d) * 65;
            }
          }
          if (state.boss && Math.hypot(state.boss.x - p.x, state.boss.y - p.y) < maxR + state.boss.r) damageBoss(dmg * 1.25);
        } else if (id === 'pasta') {
          firePastaBarrage(3 + lv);
        } else if (id === 'magnet') {
          p.magnetPulse = 1.6;
          state.rings.push({ x: p.x, y: p.y, r: 24, maxR: 260 + lv * 40, color: '#FFCA28', life: 0.55 });
          SFX.levelUp();
          for (const e of state.enemies) {
            const d = Math.hypot(e.x - p.x, e.y - p.y);
            if (d < 240 + lv * 35) dealDamage(e, 28 + lv * 14, '#FFCA28');
          }
          if (state.boss && Math.hypot(state.boss.x - p.x, state.boss.y - p.y) < 250 + state.boss.r) damageBoss(36 + lv * 16);
          showToast('Masala Magnet Nova!');
        } else if (id === 'meteor') {
          const count = 2 + lv;
          SFX.slam();
          for (let i = 0; i < count; i++) {
            const target = state.enemies[i % Math.max(1, state.enemies.length)] || state.boss || { x: p.x + (Math.random() - 0.5) * 320, y: p.y + (Math.random() - 0.5) * 240 };
            state.meteors.push({
              x: target.x + (Math.random() - 0.5) * 70,
              y: target.y + (Math.random() - 0.5) * 70,
              r: 64 + lv * 10,
              t: 0.65 + i * 0.14,
              maxT: 0.65 + i * 0.14,
              dmg: 70 + lv * 26
            });
          }
          showToast('Paneer Meteor Rain!');
        }
        syncHud();
      }

      function firePastaBarrage(count) {
        const p = state.player;
        const lv = Math.max(1, state.abLv.pasta);
        for (let i = 0; i < count; i++) {
          const spread = (i - (count - 1) * 0.5) * 0.24;
          const ang = p.aim + spread;
          state.projectiles.push({
            x: p.x, y: p.y,
            vx: Math.cos(ang) * 430,
            vy: Math.sin(ang) * 430,
            dmg: 22 + lv * 8,
            life: 2.1,
            rot: ang
          });
        }
        SFX.pop();
      }

      function openDraft() {
        setPhase('draft');
        SFX.levelUp();
        const pool = ABILITIES.filter((a) => state.abLv[a.id] < 5).sort(() => Math.random() - 0.5).slice(0, 3);
        if (!pool.length) { setPhase('playing'); return; }
        const grid = document.getElementById('draftGrid');
        grid.innerHTML = pool.map((ab, idx) => {
          const cur = state.abLv[ab.id];
          return `
            <button type="button" class="draft-card" data-pick="${ab.id}">
              <div style="font-size:22px;">${ab.icon} <span style="font-size:11px;color:var(--orange);font-weight:900;">[${idx + 1}]</span></div>
              <div class="draft-title">${ab.title}</div>
              <div class="draft-desc">${cur === 0 ? 'UNLOCK Power' : `Upgrade Lv.${cur} → Lv.${cur + 1}`} • ${ab.desc}</div>
            </button>
          `;
        }).join('');
        grid.querySelectorAll('.draft-card').forEach((card) => {
          card.addEventListener('click', () => {
            const id = card.dataset.pick;
            state.abLv[id] = Math.min(5, state.abLv[id] + 1);
            state.player.hp = Math.min(state.player.maxHp, state.player.hp + 15);
            showToast(`${ABILITIES.find((a) => a.id === id).title} → Lv.${state.abLv[id]}!`);
            SFX.pop();
            syncHud();
            setPhase('playing');
          });
        });
      }

      function finishGame(victory) {
        if (state.score > state.bestScore) {
          state.bestScore = state.score;
          try { localStorage.setItem(BEST_KEY, String(state.bestScore)); } catch (_) {}
        }
        document.getElementById('endKicker').textContent = victory ? 'Vault Key Restored!' : 'Siege Fallen';
        document.getElementById('endTitle').textContent = victory ? 'Victory!' : 'Defeated by Diet Zombies';
        document.getElementById('endSub').textContent = victory
          ? 'You defeated the Food Inspector and reclaimed the cheesy food storage!'
          : 'Collect more Pizza, Chaat, Burger & Pasta fragments and strike back.';
        document.getElementById('stScore').textContent = state.score;
        document.getElementById('stBest').textContent = state.bestScore;
        document.getElementById('stKills').textContent = state.kills;
        document.getElementById('stFrags').textContent = state.fragsCollected;
        if (victory) SFX.win();
        setPhase(victory ? 'victory' : 'defeat');
      }

      // =====================================================
      // VECTOR CANVAS DRAWING (Logo Character, Foods, Zombies, Boss)
      // =====================================================
      function drawFoodFragment(f, x, y, scale = 1) {
        ctx.save();
        ctx.translate(x, y);
        ctx.scale(scale, scale);

        ctx.fillStyle = 'rgba(0,0,0,0.34)';
        ctx.beginPath();
        ctx.ellipse(0, 14, 13, 5, 0, 0, Math.PI * 2);
        ctx.fill();

        if (f.id === 'pizza') {
          ctx.rotate(-0.2);
          ctx.beginPath();
          ctx.moveTo(0, -16);
          ctx.lineTo(14, 11);
          ctx.lineTo(-14, 11);
          ctx.closePath();
          ctx.fillStyle = '#FFCA28';
          ctx.fill();
          ctx.lineWidth = 2.2;
          ctx.strokeStyle = '#7c2d12';
          ctx.stroke();
          ctx.strokeStyle = '#F26522';
          ctx.lineWidth = 5.5;
          ctx.lineCap = 'round';
          ctx.beginPath();
          ctx.moveTo(-13, 10.5);
          ctx.lineTo(13, 10.5);
          ctx.stroke();
          ctx.fillStyle = '#dc2626';
          ctx.beginPath();
          ctx.arc(-4, 2, 2.8, 0, Math.PI * 2);
          ctx.arc(4.5, 5.5, 2.5, 0, Math.PI * 2);
          ctx.fill();
        } else if (f.id === 'chaat') {
          ctx.fillStyle = '#d99b4e';
          ctx.beginPath();
          ctx.arc(0, 1, 13, 0, Math.PI * 2);
          ctx.fill();
          ctx.lineWidth = 2.2;
          ctx.strokeStyle = '#451a03';
          ctx.stroke();
          ctx.fillStyle = '#4CAF50';
          ctx.beginPath();
          ctx.arc(0, 0, 9.5, 0, Math.PI * 2);
          ctx.fill();
          ctx.strokeStyle = '#9a3412';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(-6, -2);
          ctx.quadraticCurveTo(0, 5, 6, -1.5);
          ctx.stroke();
          ctx.fillStyle = '#FFCA28';
          ctx.fillRect(-5.5, 2.2, 11, 2.2);
        } else if (f.id === 'burger') {
          ctx.fillStyle = '#d97706';
          ctx.beginPath(); ctx.roundRect(-13, 5, 26, 6.5, 3); ctx.fill();
          ctx.fillStyle = '#5c2d16';
          ctx.beginPath(); ctx.roundRect(-12, 1, 24, 4.8, 2); ctx.fill();
          ctx.fillStyle = '#FFCA28';
          ctx.beginPath(); ctx.moveTo(-13, 0.5); ctx.lineTo(13, 0.5); ctx.lineTo(8, 5.5); ctx.lineTo(-3, 4); ctx.closePath(); ctx.fill();
          ctx.fillStyle = '#4CAF50';
          ctx.beginPath(); ctx.roundRect(-13, -3.5, 26, 4, 2); ctx.fill();
          ctx.fillStyle = '#f59e0b';
          ctx.beginPath(); ctx.arc(0, -3.5, 12.5, Math.PI, 0); ctx.closePath(); ctx.fill();
          ctx.lineWidth = 2; ctx.strokeStyle = '#451a03'; ctx.stroke();
        } else {
          ctx.fillStyle = '#fde68a';
          ctx.beginPath(); ctx.ellipse(0, 0, 13, 10, 0.25, 0, Math.PI * 2); ctx.fill();
          ctx.lineWidth = 2.2; ctx.strokeStyle = '#92400e'; ctx.stroke();
          ctx.strokeStyle = '#EF4444'; ctx.lineWidth = 2.5;
          ctx.beginPath(); ctx.moveTo(-8, -3); ctx.quadraticCurveTo(0, 6, 8, -2.5); ctx.stroke();
          ctx.fillStyle = '#22c55e';
          ctx.beginPath(); ctx.ellipse(5, -6, 4, 2.2, -0.5, 0, Math.PI * 2); ctx.fill();
        }
        ctx.restore();
      }

      function drawLogoPlayer(p) {
        const spd = Math.hypot(p.vx, p.vy);
        const bob = Math.sin(p.bob) * (spd > 15 ? 4 : 1.5);
        const tilt = Math.max(-0.22, Math.min(0.22, p.vx * 0.0007));

        ctx.save();
        ctx.translate(p.x, p.y);

        // Warm glow base
        const g = ctx.createRadialGradient(0, 4, 4, 0, 4, p.r + 22);
        g.addColorStop(0, 'rgba(242, 101, 34, 0.35)');
        g.addColorStop(1, 'rgba(242, 101, 34, 0)');
        ctx.fillStyle = g;
        ctx.beginPath(); ctx.arc(0, 4, p.r + 22, 0, Math.PI * 2); ctx.fill();

        // Facing arrow
        ctx.save();
        ctx.rotate(p.aim);
        ctx.fillStyle = '#FFCA28';
        ctx.strokeStyle = '#120d0a';
        ctx.lineWidth = 1.6;
        ctx.beginPath();
        ctx.moveTo(p.r + 20, 0);
        ctx.lineTo(p.r + 10, -6);
        ctx.lineTo(p.r + 10, 6);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
        ctx.restore();

        // Shadow
        ctx.fillStyle = 'rgba(0,0,0,0.42)';
        ctx.beginPath(); ctx.ellipse(0, p.r + 5, p.r * 0.9, 7, 0, 0, Math.PI * 2); ctx.fill();

        ctx.translate(0, bob);
        ctx.rotate(tilt);

        // Cream badge with orange rim
        ctx.beginPath();
        ctx.arc(0, 5, p.r * 0.92, 0, Math.PI * 2);
        ctx.fillStyle = p.invuln > 0 ? '#fecaca' : '#fff8eb';
        ctx.fill();
        ctx.lineWidth = 4;
        ctx.strokeStyle = '#F26522';
        ctx.stroke();

        // Leafy green chef's hat (#4CAF50)
        ctx.fillStyle = '#4CAF50';
        ctx.strokeStyle = '#120d0a';
        ctx.lineWidth = 3.5;
        ctx.beginPath();
        ctx.moveTo(-19, 4);
        ctx.bezierCurveTo(-32, 4, -34, -9, -24, -18);
        ctx.bezierCurveTo(-24, -31, -9, -38, 0, -36);
        ctx.bezierCurveTo(9, -38, 24, -31, 24, -18);
        ctx.bezierCurveTo(34, -9, 32, 4, 19, 4);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        // Bold orange "C"
        ctx.fillStyle = '#F26522';
        ctx.strokeStyle = '#120d0a';
        ctx.lineWidth = 1.6;
        ctx.font = '900 29px Georgia, serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText('C', 0, 11);
        ctx.strokeText('C', 0, 11);

        ctx.restore();
      }

      function drawZombie(e) {
        ctx.save();
        ctx.translate(e.x, e.y);
        ctx.fillStyle = 'rgba(0,0,0,0.32)';
        ctx.beginPath(); ctx.ellipse(0, e.r * 0.9, e.r * 0.8, 5, 0, 0, Math.PI * 2); ctx.fill();

        ctx.strokeStyle = '#0d1b0e';
        ctx.lineWidth = 2.4;
        if (e.name === 'Broccoli') {
          ctx.fillStyle = e.hitFlash > 0 ? '#fff' : '#84cc16';
          ctx.fillRect(-5, 3, 10, 13);
          ctx.fillStyle = e.hitFlash > 0 ? '#fff' : '#15803d';
          ctx.beginPath(); ctx.arc(-9, -4, 10, 0, Math.PI * 2); ctx.arc(9, -4, 10, 0, Math.PI * 2); ctx.arc(0, -11, 11.5, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        } else if (e.name === 'Salad') {
          ctx.fillStyle = e.hitFlash > 0 ? '#fff' : '#e2e8f0';
          ctx.beginPath(); ctx.arc(0, 2, e.r, 0, Math.PI); ctx.closePath(); ctx.fill(); ctx.stroke();
          ctx.fillStyle = '#22c55e';
          ctx.beginPath(); ctx.arc(-7, -2, 8, 0, Math.PI * 2); ctx.arc(6, -3, 8, 0, Math.PI * 2); ctx.arc(0, -7, 7, 0, Math.PI * 2); ctx.fill();
        } else {
          ctx.fillStyle = e.hitFlash > 0 ? '#fff' : (e.name === 'Kale' ? '#166534' : '#65a30d');
          ctx.beginPath(); ctx.roundRect(-e.r * 0.65, -e.r, e.r * 1.3, e.r * 2, 8); ctx.fill(); ctx.stroke();
        }
        ctx.fillStyle = '#fef08a';
        ctx.beginPath(); ctx.arc(-5, -3, 2.5, 0, Math.PI * 2); ctx.arc(5, -3, 2.5, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
      }

      function drawRadar(targetX, targetY, color, label) {
        const dx = targetX - state.player.x;
        const dy = targetY - state.player.y;
        if (Math.abs(dx) < vw * 0.44 && Math.abs(dy) < vh * 0.42) return;
        const ang = Math.atan2(dy, dx);
        const rx = vw * 0.5 + Math.cos(ang) * (Math.min(vw, vh) * 0.4);
        const ry = vh * 0.5 + Math.sin(ang) * (Math.min(vw, vh) * 0.36);
        ctx.save();
        ctx.translate(rx, ry);
        ctx.rotate(ang);
        ctx.fillStyle = color;
        ctx.strokeStyle = '#140f0c';
        ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(14, 0); ctx.lineTo(-9, -8); ctx.lineTo(-9, 8); ctx.closePath(); ctx.fill(); ctx.stroke();
        ctx.restore();
        ctx.fillStyle = color;
        ctx.font = '900 10px system-ui';
        ctx.textAlign = 'center';
        ctx.fillText(label, rx, ry - 14);
      }

      // =====================================================
      // MAIN UPDATE & RENDER LOOP
      // =====================================================
      let lastTime = performance.now();

      function update(dt) {
        if (state.toastTimer > 0) {
          state.toastTimer -= dt;
          if (state.toastTimer <= 0) document.getElementById('toast').classList.remove('show');
        }
        if (state.phase !== 'playing') return;

        const p = state.player;
        if (p.invuln > 0) p.invuln -= dt;
        if (p.dashCd > 0) p.dashCd -= dt;
        if (p.dashTimer > 0) p.dashTimer -= dt;
        if (p.magnetPulse > 0) p.magnetPulse -= dt;

        for (const k of Object.keys(state.abCd)) {
          if (state.abCd[k] > 0) state.abCd[k] = Math.max(0, state.abCd[k] - dt);
        }

        // Automatically cast all unlocked skills whenever their cooldown finishes
        const hasTargets = state.enemies.length > 0 || Boolean(state.boss);
        for (const ab of ABILITIES) {
          if (ab.id === 'orbit') continue;
          if (state.abLv[ab.id] > 0 && state.abCd[ab.id] <= 0) {
            if (ab.id === 'magnet' && state.fragments.length > 0) {
              castAbility('magnet');
            } else if (hasTargets) {
              // Smart auto-aim toward closest target for Pasta Barrage
              if (ab.id === 'pasta') {
                const target = state.boss || state.enemies.reduce((best, e) =>
                  Math.hypot(e.x - p.x, e.y - p.y) < Math.hypot(best.x - p.x, best.y - p.y) ? e : best
                , state.enemies[0]);
                if (target) p.aim = Math.atan2(target.y - p.y, target.x - p.x);
              }
              castAbility(ab.id);
            }
          }
        }

        // Movement
        let mx = 0, my = 0;
        if (keys.KeyW || keys.ArrowUp) my -= 1;
        if (keys.KeyS || keys.ArrowDown) my += 1;
        if (keys.KeyA || keys.ArrowLeft) mx -= 1;
        if (keys.KeyD || keys.ArrowRight) mx += 1;
        if (joy.active) { mx += joy.dx; my += joy.dy; }

        const speed = p.dashTimer > 0 ? 540 : 250;
        const mag = Math.hypot(mx, my);
        if (mag > 0.05) {
          p.vx = (mx / Math.max(1, mag)) * speed;
          p.vy = (my / Math.max(1, mag)) * speed;
          p.aim = Math.atan2(p.vy, p.vx);
          p.bob += dt * (p.dashTimer > 0 ? 22 : 12);
        } else {
          p.vx *= 0.8;
          p.vy *= 0.8;
        }
        p.x += p.vx * dt;
        p.y += p.vy * dt;

        // Siege timer -> Food Inspector Boss
        if (!state.boss && !state.vaultKey) {
          state.siegeLeft = Math.max(0, state.siegeLeft - dt);
          if (state.siegeLeft <= 0) summonBoss();
        }

        // Orbiting pizza wedges hit detection
        state.orbitAngle += dt * (2.6 + state.abLv.orbit * 0.4);
        const orbCount = 1 + state.abLv.orbit;
        const orbR = 62 + state.abLv.orbit * 6;
        for (let i = 0; i < orbCount; i++) {
          const a = state.orbitAngle + (Math.PI * 2 * i) / orbCount;
          const ox = p.x + Math.cos(a) * orbR;
          const oy = p.y + Math.sin(a) * orbR;
          for (const e of state.enemies) {
            if (Math.hypot(e.x - ox, e.y - oy) < e.r + 16 && e.hitFlash <= 0) {
              dealDamage(e, 18 + state.abLv.orbit * 7, '#F26522');
              SFX.pop();
            }
          }
          if (state.boss && Math.hypot(state.boss.x - ox, state.boss.y - oy) < state.boss.r + 16 && state.boss.hitFlash <= 0) {
            damageBoss(16 + state.abLv.orbit * 6);
          }
        }

        // Spawn & prune fragments around camera
        state.spawnFragCd -= dt;
        if (state.spawnFragCd <= 0 && state.fragments.length < 28) {
          state.spawnFragCd = 0.55;
          spawnFragment();
        }
        state.fragments = state.fragments.filter((f) => Math.hypot(f.x - p.x, f.y - p.y) < 1200);

        for (let i = state.fragments.length - 1; i >= 0; i--) {
          const f = state.fragments[i];
          f.bob += dt * 4;
          const d = Math.hypot(p.x - f.x, p.y - f.y) || 1;
          const pullR = p.magnetPulse > 0 ? 520 : 125;
          if (d < pullR) {
            const pull = p.magnetPulse > 0 ? 540 : 280;
            f.x += ((p.x - f.x) / d) * pull * dt;
            f.y += ((p.y - f.y) / d) * pull * dt;
          }
          if (d < p.r + f.r + 4) {
            state.fragsCollected += 1;
            state.score += f.score;
            state.xp += f.xp;
            SFX.chime();
            addParticles(f.x, f.y, f.color, 6);
            state.fragments.splice(i, 1);
            if (state.xp >= state.xpNeed) {
              state.xp -= state.xpNeed;
              state.level += 1;
              state.xpNeed = Math.round(state.xpNeed * 1.32);
              openDraft();
              return;
            }
          }
        }

        // Spawn & update diet zombies
        state.spawnEnemyCd -= dt;
        if (state.spawnEnemyCd <= 0 && state.enemies.length < 18 + state.level * 2) {
          state.spawnEnemyCd = Math.max(0.45, 1.4 - state.level * 0.08);
          spawnEnemy();
        }
        for (let i = state.enemies.length - 1; i >= 0; i--) {
          const e = state.enemies[i];
          if (e.hitFlash > 0) e.hitFlash -= dt;
          if (e.hp <= 0) {
            state.kills += 1;
            state.score += 110;
            addParticles(e.x, e.y, '#4CAF50', 10);
            state.enemies.splice(i, 1);
            continue;
          }
          const d = Math.hypot(p.x - e.x, p.y - e.y) || 1;
          if (d > 1400) { state.enemies.splice(i, 1); continue; }
          e.x += ((p.x - e.x) / d) * e.speed * dt;
          e.y += ((p.y - e.y) / d) * e.speed * dt;
          if (d < p.r + e.r && p.invuln <= 0) {
            p.hp -= e.dmg;
            p.invuln = 0.65;
            state.shake = 9;
            SFX.hit();
            if (p.hp <= 0) { finishGame(false); return; }
          }
        }

        // Boss AI (telegraphed slam / charge)
        if (state.boss) {
          const b = state.boss;
          if (b.hitFlash > 0) b.hitFlash -= dt;
          const d = Math.hypot(p.x - b.x, p.y - b.y) || 1;
          if (b.chargeTimer > 0) {
            b.chargeTimer -= dt;
            b.x += b.chargeVx * dt;
            b.y += b.chargeVy * dt;
          } else if (b.telegraph) {
            b.telegraph.t -= dt;
            if (b.telegraph.t <= 0) {
              if (b.telegraph.type === 'slam') {
                state.shake = 14;
                SFX.slam();
                state.rings.push({ x: b.telegraph.x, y: b.telegraph.y, r: 20, maxR: b.telegraph.r, color: '#EF4444', life: 0.45 });
                if (Math.hypot(p.x - b.telegraph.x, p.y - b.telegraph.y) < b.telegraph.r + p.r && p.invuln <= 0) {
                  p.hp -= 18; p.invuln = 0.8; SFX.hit();
                  if (p.hp <= 0) { finishGame(false); return; }
                }
              } else {
                const ang = Math.atan2(p.y - b.y, p.x - b.x);
                b.chargeVx = Math.cos(ang) * 440;
                b.chargeVy = Math.sin(ang) * 440;
                b.chargeTimer = 0.55;
              }
              b.telegraph = null;
            }
          } else {
            b.x += ((p.x - b.x) / d) * b.speed * dt;
            b.y += ((p.y - b.y) / d) * b.speed * dt;
            b.attackCd -= dt;
            if (b.attackCd <= 0) {
              b.attackCd = 3.1;
              b.telegraph = Math.random() < 0.5
                ? { type: 'slam', x: p.x, y: p.y, r: 105, t: 0.9, maxT: 0.9 }
                : { type: 'charge', x: b.x, y: b.y, r: 50, t: 0.65, maxT: 0.65 };
            }
          }
          if (d < p.r + b.r && p.invuln <= 0) {
            p.hp -= 15; p.invuln = 0.8; state.shake = 10; SFX.hit();
            if (p.hp <= 0) { finishGame(false); return; }
          }
        }

        // Vault Key pickup
        if (state.vaultKey) {
          state.vaultKey.bob += dt * 4;
          if (Math.hypot(state.vaultKey.x - p.x, state.vaultKey.y - p.y) < state.vaultKey.r + p.r + 12) {
            state.score += 1500;
            finishGame(true);
            return;
          }
        }

        // Projectiles (homing pasta)
        for (let i = state.projectiles.length - 1; i >= 0; i--) {
          const pr = state.projectiles[i];
          const target = state.boss || state.enemies[0];
          if (target) {
            const ang = Math.atan2(target.y - pr.y, target.x - pr.x);
            pr.vx += Math.cos(ang) * 460 * dt;
            pr.vy += Math.sin(ang) * 460 * dt;
          }
          pr.x += pr.vx * dt;
          pr.y += pr.vy * dt;
          pr.rot = Math.atan2(pr.vy, pr.vx);
          pr.life -= dt;
          let hit = false;
          for (const e of state.enemies) {
            if (Math.hypot(e.x - pr.x, e.y - pr.y) < e.r + 12) {
              dealDamage(e, pr.dmg, '#FFCA28');
              addParticles(pr.x, pr.y, '#FFCA28', 6);
              hit = true;
              break;
            }
          }
          if (!hit && state.boss && Math.hypot(state.boss.x - pr.x, state.boss.y - pr.y) < state.boss.r + 12) {
            damageBoss(pr.dmg);
            hit = true;
          }
          if (hit || pr.life <= 0) state.projectiles.splice(i, 1);
        }

        // Meteors
        for (let i = state.meteors.length - 1; i >= 0; i--) {
          const m = state.meteors[i];
          m.t -= dt;
          if (m.t <= 0) {
            state.shake = Math.max(state.shake, 9);
            SFX.slam();
            addParticles(m.x, m.y, '#F26522', 16);
            state.rings.push({ x: m.x, y: m.y, r: 10, maxR: m.r, color: '#FFCA28', life: 0.35 });
            for (const e of state.enemies) {
              if (Math.hypot(e.x - m.x, e.y - m.y) < m.r + e.r) dealDamage(e, m.dmg, '#F26522');
            }
            if (state.boss && Math.hypot(state.boss.x - m.x, state.boss.y - m.y) < m.r + state.boss.r) damageBoss(m.dmg * 1.2);
            state.meteors.splice(i, 1);
          }
        }

        // Rings, particles, popups
        for (let i = state.rings.length - 1; i >= 0; i--) {
          const rg = state.rings[i];
          rg.r += (rg.maxR - rg.r) * dt * 11;
          rg.life -= dt;
          if (rg.life <= 0) state.rings.splice(i, 1);
        }
        for (let i = state.particles.length - 1; i >= 0; i--) {
          const pt = state.particles[i];
          pt.x += pt.vx * dt; pt.y += pt.vy * dt; pt.life -= dt;
          if (pt.life <= 0) state.particles.splice(i, 1);
        }
        for (let i = state.popups.length - 1; i >= 0; i--) {
          const pop = state.popups[i];
          pop.y -= 34 * dt; pop.life -= dt * 1.3;
          if (pop.life <= 0) state.popups.splice(i, 1);
        }

        syncHud();
      }

      function draw() {
        ctx.clearRect(0, 0, vw, vh);
        ctx.save();

        // Strict camera lock on player + subtle micro-shake
        let sx = 0, sy = 0;
        if (state.shake > 0.2) {
          sx = (Math.random() - 0.5) * state.shake;
          sy = (Math.random() - 0.5) * state.shake;
          state.shake *= 0.84;
        }
        const camX = state.player.x - vw * 0.5 + sx;
        const camY = state.player.y - vh * 0.5 + sy;
        ctx.translate(-camX, -camY);

        // Infinite deterministic 320x320 kitchen floor chunks
        const sxChunk = Math.floor(camX / CHUNK_SIZE) - 1;
        const exChunk = Math.floor((camX + vw) / CHUNK_SIZE) + 1;
        const syChunk = Math.floor(camY / CHUNK_SIZE) - 1;
        const eyChunk = Math.floor((camY + vh) / CHUNK_SIZE) + 1;

        for (let tx = sxChunk; tx <= exChunk; tx++) {
          for (let ty = syChunk; ty <= eyChunk; ty++) {
            const x = tx * CHUNK_SIZE;
            const y = ty * CHUNK_SIZE;
            const h = hash2(tx, ty);
            ctx.fillStyle = (tx + ty) % 2 === 0 ? '#231b16' : '#29201a';
            ctx.fillRect(x, y, CHUNK_SIZE, CHUNK_SIZE);
            ctx.strokeStyle = 'rgba(255, 248, 235, 0.06)';
            ctx.lineWidth = 2;
            ctx.strokeRect(x, y, CHUNK_SIZE, CHUNK_SIZE);

            // Inner subtle grout cross
            ctx.strokeStyle = 'rgba(255, 248, 235, 0.03)';
            ctx.beginPath();
            ctx.moveTo(x + CHUNK_SIZE / 2, y); ctx.lineTo(x + CHUNK_SIZE / 2, y + CHUNK_SIZE);
            ctx.moveTo(x, y + CHUNK_SIZE / 2); ctx.lineTo(x + CHUNK_SIZE, y + CHUNK_SIZE / 2);
            ctx.stroke();

            // Decorative spice sack / chalk mark
            if (h > 0.7) {
              ctx.fillStyle = 'rgba(242, 101, 34, 0.08)';
              ctx.beginPath();
              ctx.arc(x + 90, y + 90, 22, 0, Math.PI * 2);
              ctx.fill();
            } else if (h < 0.22) {
              ctx.strokeStyle = 'rgba(76, 175, 80, 0.1)';
              ctx.lineWidth = 3;
              ctx.beginPath();
              ctx.arc(x + 220, y + 210, 28, 0, Math.PI * 1.4);
              ctx.stroke();
            }
          }
        }

        // Boss telegraphs
        if (state.boss && state.boss.telegraph) {
          const tl = state.boss.telegraph;
          ctx.fillStyle = 'rgba(239, 68, 68, 0.18)';
          ctx.strokeStyle = '#EF4444';
          ctx.lineWidth = 3;
          ctx.beginPath();
          ctx.arc(tl.x, tl.y, tl.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
        }

        // Meteor telegraphs
        for (const m of state.meteors) {
          ctx.fillStyle = 'rgba(255, 202, 40, 0.16)';
          ctx.strokeStyle = '#FFCA28';
          ctx.lineWidth = 2.5;
          ctx.setLineDash([6, 5]);
          ctx.beginPath(); ctx.arc(m.x, m.y, m.r, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
          ctx.setLineDash([]);
        }

        // Rings
        for (const rg of state.rings) {
          ctx.globalAlpha = Math.max(0, rg.life * 2);
          ctx.strokeStyle = rg.color;
          ctx.lineWidth = 5;
          ctx.beginPath(); ctx.arc(rg.x, rg.y, rg.r, 0, Math.PI * 2); ctx.stroke();
        }
        ctx.globalAlpha = 1;

        // Food fragments
        for (const f of state.fragments) {
          drawFoodFragment(f, f.x, f.y + Math.sin(f.bob) * 3, 1);
        }

        // Diet zombies
        for (const e of state.enemies) drawZombie(e);

        // Food Inspector Boss
        if (state.boss) {
          const b = state.boss;
          ctx.save();
          ctx.translate(b.x, b.y);
          ctx.fillStyle = 'rgba(0,0,0,0.42)';
          ctx.beginPath(); ctx.ellipse(0, b.r + 6, b.r * 0.9, 8, 0, 0, Math.PI * 2); ctx.fill();
          ctx.beginPath(); ctx.arc(0, 0, b.r, 0, Math.PI * 2);
          ctx.fillStyle = b.hitFlash > 0 ? '#fecaca' : '#263238';
          ctx.fill();
          ctx.lineWidth = 5; ctx.strokeStyle = '#EF4444'; ctx.stroke();
          // Visor
          ctx.fillStyle = '#F26522';
          ctx.fillRect(-26, -16, 52, 12);
          // Clipboard
          ctx.fillStyle = '#fff8eb';
          ctx.fillRect(16, 4, 18, 24);
          ctx.strokeStyle = '#140f0c'; ctx.lineWidth = 2; ctx.strokeRect(16, 4, 18, 24);
          // Whistle
          ctx.fillStyle = '#FFCA28';
          ctx.beginPath(); ctx.arc(-10, 16, 7, 0, Math.PI * 2); ctx.fill();
          ctx.restore();
        }

        // Vault Key
        if (state.vaultKey) {
          const k = state.vaultKey;
          const ky = k.y + Math.sin(k.bob) * 7;
          ctx.beginPath(); ctx.arc(k.x, ky, k.r + 12, 0, Math.PI * 2);
          ctx.fillStyle = 'rgba(255, 202, 40, 0.34)'; ctx.fill();
          ctx.fillStyle = '#FFCA28';
          ctx.strokeStyle = '#140f0c';
          ctx.lineWidth = 3;
          ctx.fillRect(k.x - 16, ky - 5, 36, 10);
          ctx.strokeRect(k.x - 16, ky - 5, 36, 10);
          ctx.beginPath(); ctx.arc(k.x - 18, ky, 10, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        }

        // Orbiting pizza wedges
        const p = state.player;
        const orbCount = 1 + state.abLv.orbit;
        const orbR = 62 + state.abLv.orbit * 6;
        for (let i = 0; i < orbCount; i++) {
          const a = state.orbitAngle + (Math.PI * 2 * i) / orbCount;
          drawFoodFragment({ id: 'pizza' }, p.x + Math.cos(a) * orbR, p.y + Math.sin(a) * orbR, 0.85);
        }

        // Pasta projectiles
        for (const pr of state.projectiles) {
          ctx.save();
          ctx.translate(pr.x, pr.y);
          ctx.rotate(pr.rot);
          ctx.strokeStyle = '#fde68a';
          ctx.lineWidth = 5;
          ctx.lineCap = 'round';
          ctx.beginPath(); ctx.moveTo(-10, -2); ctx.quadraticCurveTo(0, 6, 10, -2); ctx.stroke();
          ctx.strokeStyle = '#EF4444'; ctx.lineWidth = 2; ctx.stroke();
          ctx.restore();
        }

        // Player (Chaat Puchka Logo Character)
        drawLogoPlayer(p);

        // Particles & Popups
        for (const pt of state.particles) {
          ctx.globalAlpha = Math.max(0, pt.life);
          ctx.fillStyle = pt.color;
          ctx.beginPath(); ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2); ctx.fill();
        }
        ctx.globalAlpha = 1;
        ctx.font = '900 13px system-ui';
        ctx.textAlign = 'center';
        for (const pop of state.popups) {
          ctx.globalAlpha = Math.max(0, pop.life);
          ctx.fillStyle = pop.color;
          ctx.fillText(pop.text, pop.x, pop.y);
        }
        ctx.globalAlpha = 1;

        ctx.restore();

        // Screen-space Radar Pointers
        if (state.vaultKey) drawRadar(state.vaultKey.x, state.vaultKey.y, '#FFCA28', 'KEY');
        else if (state.boss) drawRadar(state.boss.x, state.boss.y, '#EF4444', 'BOSS');
        else if (state.fragments.length) drawRadar(state.fragments[0].x, state.fragments[0].y, '#4CAF50', 'FOOD');

        // Virtual Touch Joystick graphic
        if (joy.active) {
          ctx.strokeStyle = 'rgba(255,248,235,0.45)';
          ctx.lineWidth = 2.5;
          ctx.beginPath(); ctx.arc(joy.sx, joy.sy, 46, 0, Math.PI * 2); ctx.stroke();
          ctx.fillStyle = 'rgba(242,101,34,0.85)';
          ctx.beginPath(); ctx.arc(joy.sx + joy.dx * 46, joy.sy + joy.dy * 46, 18, 0, Math.PI * 2); ctx.fill();
        }
      }

      function loop(now) {
        const dt = Math.min(0.05, (now - lastTime) / 1000);
        lastTime = now;
        update(dt);
        draw();
        requestAnimationFrame(loop);
      }

      // =====================================================
      // WIRE TOP HUD & MODAL CONTROLS
      // =====================================================
      document.querySelectorAll('.dur-btn').forEach((b) => {
        if (!b.dataset.dur) return;
        b.addEventListener('click', () => {
          state.siegeDuration = Number(b.dataset.dur);
          document.querySelectorAll('.dur-btn[data-dur]').forEach((x) => x.classList.toggle('active', x === b));
        });
      });

      document.getElementById('playNowBtn').addEventListener('click', () => startNewGame(state.siegeDuration));
      document.getElementById('replayBtn').addEventListener('click', () => startNewGame(state.siegeDuration));
      document.getElementById('restartBtn').addEventListener('click', () => startNewGame(state.siegeDuration));
      document.getElementById('pauseRestartBtn').addEventListener('click', () => startNewGame(state.siegeDuration));
      document.getElementById('pauseBtn').addEventListener('click', () => {
        if (state.phase === 'playing') setPhase('paused');
        else if (state.phase === 'paused') setPhase('playing');
      });
      document.getElementById('resumeBtn').addEventListener('click', () => setPhase('playing'));
      document.getElementById('skipBossBtn').addEventListener('click', () => {
        if (state.phase === 'intro') startNewGame(state.siegeDuration);
        setPhase('playing');
        summonBoss();
      });
      document.getElementById('pauseBossBtn').addEventListener('click', () => {
        setPhase('playing');
        summonBoss();
      });
      document.getElementById('audioBtn').addEventListener('click', (e) => {
        const on = SFX.toggle();
        e.target.textContent = on ? 'SFX ON' : 'MUTED';
      });

      // Editable Kitchen Order ETA (08:00 default)
      const etaPill = document.getElementById('etaPill');
      const etaDisplay = document.getElementById('etaDisplay');
      const etaInput = document.getElementById('etaInput');
      function drawEta() { etaDisplay.textContent = formatMMSS(state.etaSec); }
      etaPill.addEventListener('click', () => {
        etaInput.value = etaDisplay.textContent;
        etaDisplay.style.display = 'none';
        etaInput.style.display = 'inline-block';
        etaInput.focus();
        etaInput.select();
      });
      function commitEta() {
        const parts = etaInput.value.trim().split(':');
        let sec = state.etaSec;
        if (parts.length === 2) sec = Math.max(0, (Number(parts[0]) || 0) * 60 + (Number(parts[1]) || 0));
        else if (!Number.isNaN(Number(etaInput.value))) sec = Math.max(0, Number(etaInput.value) * 60);
        state.etaSec = sec;
        state.etaRunning = sec > 0;
        state.etaDone = false;
        etaInput.style.display = 'none';
        etaDisplay.style.display = 'inline';
        drawEta();
      }
      etaInput.addEventListener('blur', commitEta);
      etaInput.addEventListener('keydown', (e) => { if (e.key === 'Enter') commitEta(); });
      setInterval(() => {
        if (!state.etaRunning) return;
        if (state.etaSec > 0) { state.etaSec -= 1; drawEta(); }
        else if (!state.etaDone) {
          state.etaDone = true;
          state.etaRunning = false;
          etaDisplay.textContent = 'READY';
          SFX.win();
          showToast('Your Chaat Puchka order is READY!');
        }
      }, 1000);

      // Boot
      window.addEventListener('resize', resize);
      resize();
      drawEta();
      renderDock();
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>

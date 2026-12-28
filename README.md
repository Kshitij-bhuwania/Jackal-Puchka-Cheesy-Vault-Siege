<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Jackal Puchka: Cheesy Vault Siege — Chaat Puchka</title>
  <style>
    :root {
      --espresso: #140f0c;
      --panel: rgba(24, 18, 15, 0.9);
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
      background: rgba(18, 13, 10, 0.92);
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
    }
    .hud-btn:active { transform: scale(0.95); }
    .hud-btn-orange { background: var(--orange); color: #140f0c; border-color: transparent; }
    .hud-btn-green { background: var(--green); color: #0b1a0c; border-color: transparent; }

    .status-float {
      position: fixed;
      top: 54px;
      left: 10px;
      width: 224px;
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
      align-items: center;
      font-size: 10px;
      font-weight: 800;
      margin-bottom: 3px;
      color: var(--cream-muted);
      gap: 6px;
    }

    .regen-badge {
      display: inline-flex;
      align-items: center;
      gap: 2px;
      padding: 1px 5px;
      border-radius: 999px;
      background: rgba(76, 175, 80, 0.22);
      border: 1px solid rgba(76, 175, 80, 0.7);
      color: #86efac;
      font-size: 9px;
      font-weight: 900;
      animation: regenPulse 1.4s ease-in-out infinite;
    }

    @keyframes regenPulse {
      0%, 100% { box-shadow: 0 0 0 rgba(76, 175, 80, 0); }
      50% { box-shadow: 0 0 8px rgba(76, 175, 80, 0.65); }
    }

    .bar-track {
      position: relative;
      width: 100%;
      height: 7px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.12);
      overflow: hidden;
      margin-bottom: 6px;
    }
    .bar-track:last-child { margin-bottom: 0; }
    .bar-lag {
      position: absolute;
      inset: 0 auto 0 0;
      background: rgba(255, 255, 255, 0.78);
      transition: width 180ms linear;
    }
    .bar-fill {
      position: relative;
      height: 100%;
      transition: width 90ms ease;
    }

    .boss-bar-wrap {
      position: fixed;
      top: 54px;
      left: 50%;
      transform: translateX(-50%);
      width: min(440px, calc(100vw - 260px));
      min-width: 180px;
      padding: 7px 11px;
      border-radius: 12px;
      background: rgba(40, 12, 12, 0.94);
      border: 1.5px solid var(--crimson);
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.5);
      display: none;
      z-index: 16;
      pointer-events: none;
    }
    .boss-bar-wrap.show { display: block; }

    .toast {
      position: fixed;
      top: 112px;
      left: 50%;
      transform: translateX(-50%);
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(20, 15, 12, 0.92);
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

    .ability-dock {
      position: fixed;
      bottom: 10px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 6px;
      padding: 6px 8px;
      border-radius: 16px;
      background: rgba(18, 13, 10, 0.9);
      border: 1px solid var(--border);
      backdrop-filter: blur(8px);
      z-index: 20;
      max-width: calc(100vw - 16px);
      overflow-x: auto;
    }

    .ability-slot {
      position: relative;
      width: 56px;
      height: 56px;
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
    }
    .ability-slot:active { transform: scale(0.92); }
    .ability-slot.ready { border-color: rgba(76, 175, 80, 0.72); }
    .ability-slot.locked { opacity: 0.45; }

    .ab-key { position: absolute; top: 2px; left: 4px; font-size: 9px; font-weight: 900; color: var(--gold); }
    .ab-lv { position: absolute; top: 2px; right: 4px; font-size: 9px; font-weight: 900; color: #a7f3d0; }
    .ab-icon { font-size: 18px; line-height: 1; }
    .ab-name { font-size: 8px; font-weight: 800; margin-top: 2px; color: var(--cream-muted); }
    .ab-badge {
      position: absolute;
      bottom: 1px;
      font-size: 7px;
      font-weight: 900;
      letter-spacing: 0.04em;
      padding: 0 3px;
      border-radius: 4px;
      background: rgba(0, 0, 0, 0.55);
      color: #fde68a;
    }
    .ab-cd {
      position: absolute;
      inset: 0;
      background: rgba(0, 0, 0, 0.65);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      font-weight: 900;
      color: var(--cream);
      pointer-events: none;
    }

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
      max-width: 540px;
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
    .dur-btn.active { background: var(--green); color: #071908; }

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
    .play-cta:active { transform: translateY(2px); box-shadow: 0 2px 0 var(--ink); }

    .draft-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }
    @media (max-width: 640px) {
      .draft-grid { grid-template-columns: 1fr; }
      .status-float { width: 168px; }
      .boss-bar-wrap {
        top: 138px;
        left: 10px;
        right: 10px;
        transform: none;
        width: auto;
        min-width: 0;
      }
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
    .draft-badge {
      display: inline-block;
      font-size: 9px;
      font-weight: 900;
      padding: 2px 6px;
      border-radius: 999px;
      border: 1px solid var(--ink);
      margin-bottom: 4px;
    }
    .draft-title { font-size: 13px; font-weight: 900; }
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

    .err-banner {
      position: fixed;
      bottom: 82px;
      left: 50%;
      transform: translateX(-50%);
      max-width: min(680px, calc(100vw - 24px));
      padding: 8px 12px;
      border-radius: 12px;
      background: rgba(127, 29, 29, 0.96);
      border: 1.5px solid #fca5a5;
      color: #fff;
      font-size: 11px;
      font-weight: 700;
      display: none;
      align-items: center;
      gap: 10px;
      z-index: 60;
    }
    .err-banner.show { display: flex; }
    .err-close {
      background: #fff;
      color: #7f1d1d;
      border: none;
      border-radius: 6px;
      padding: 2px 7px;
      font-size: 10px;
      font-weight: 900;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>

  <header class="hud-top">
    <div class="brand-wrap">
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
      <div class="pill" style="color:var(--gold);">Siege <span id="siegeClock">05:00</span></div>
      <div class="pill">Kills <span id="killsVal">0</span></div>
      <div class="pill">Score <span id="scoreVal">0</span></div>
      <button id="audioBtn" type="button" class="hud-btn">SFX ON</button>
      <button id="skipBossBtn" type="button" class="hud-btn hud-btn-orange">Skip to Boss</button>
      <button id="pauseBtn" type="button" class="hud-btn">Pause</button>
      <button id="restartBtn" type="button" class="hud-btn hud-btn-green">Restart</button>
    </div>
  </header>

  <div class="status-float">
    <div class="bar-row">
      <span>HP <span id="regenBadge" class="regen-badge" style="display:none;">+<span id="regenRateVal">0.0</span>/s</span></span>
      <span id="hpText">100 / 100</span>
    </div>
    <div class="bar-track">
      <div id="hpLag" class="bar-lag" style="width:100%;"></div>
      <div id="hpFill" class="bar-fill" style="background:linear-gradient(90deg,#ef4444,#F26522);width:100%;"></div>
    </div>
    <div class="bar-row"><span id="lvText">LV 1</span><span id="xpText">0 / 25 XP</span></div>
    <div class="bar-track"><div id="xpFill" class="bar-fill" style="background:linear-gradient(90deg,#4CAF50,#FFCA28);width:0%;"></div></div>
  </div>

  <div id="bossBanner" class="boss-bar-wrap">
    <div class="bar-row" style="color:#fecaca;"><span>ULTIMATE FOOD INSPECTOR</span><span id="bossHpText">12000</span></div>
    <div class="bar-track" style="height:10px;">
      <div id="bossHpLag" class="bar-lag" style="width:100%;"></div>
      <div id="bossHpFill" class="bar-fill" style="background:linear-gradient(90deg,#ef4444,#FFCA28);width:100%;"></div>
    </div>
  </div>

  <div id="toast" class="toast"></div>

  <nav id="abilityDock" class="ability-dock" aria-label="Cheesy Powers"></nav>

  <div id="errBanner" class="err-banner" role="alert">
    <span id="errText">Runtime error</span>
    <button id="errClose" type="button" class="err-close">Dismiss</button>
  </div>

  <div id="introOverlay" class="overlay show">
    <div class="card">
      <span class="kicker">Chaat Puchka • Break. Taste. Smile</span>
      <h1>Jackal Puchka: Cheesy Vault Siege</h1>
      <p>
        You are the <strong>Ultimate Chaat</strong>. Defeat broccoli zombies and healthy food inspectors (Mini Inspector,
        Diet Coach, Nutrition Auditor &amp; Kale Enforcer) to drop Pizza, Chaat, Burger &amp; Pasta fragments right where
        they fall, unlock and auto-fire cheesy powers, gain Max HP and passive regen from Lv.3+, and defeat the
        <strong>Ultimate Food Inspector</strong> to claim the <strong>Vault Key</strong>.
      </p>
      <div class="dur-row">
        <span>Siege Duration:</span>
        <button type="button" data-dur="300" class="dur-btn active">5 min</button>
        <button type="button" data-dur="420" class="dur-btn">7 min</button>
        <button type="button" data-dur="480" class="dur-btn">8 min</button>
        <button type="button" data-dur="600" class="dur-btn">10 min</button>
      </div>
      <button id="playNowBtn" type="button" class="play-cta">PLAY NOW</button>
      <div style="font-size:11px;color:#675243;font-weight:700;text-align:center;">
        Move: WASD / Arrows / Touch Joystick • Dash: Space • Powers Auto-Fire Once Unlocked
      </div>
    </div>
  </div>

  <div id="draftOverlay" class="overlay">
    <div class="card">
      <span class="kicker">Level Up! Choose 1 Upgrade</span>
      <h2>Cheesy Power Draft</h2>
      <div id="draftGrid" class="draft-grid"></div>
    </div>
  </div>

  <div id="pauseOverlay" class="overlay">
    <div class="card">
      <span class="kicker">Paused</span>
      <h2>Kitchen Timeout</h2>
      <p>Resume the siege, jump straight to the Ultimate Food Inspector boss, or restart fresh.</p>
      <div style="display:flex;gap:8px;flex-wrap:wrap;">
        <button id="resumeBtn" type="button" class="play-cta" style="padding:10px 16px;font-size:14px;">Resume</button>
        <button id="pauseBossBtn" type="button" class="dur-btn">Skip to Boss</button>
        <button id="pauseRestartBtn" type="button" class="dur-btn">Restart</button>
      </div>
    </div>
  </div>

  <div id="endOverlay" class="overlay">
    <div class="card">
      <span id="endKicker" class="kicker">Vault Key Restored!</span>
      <h2 id="endTitle">Victory!</h2>
      <p id="endSub">The Ultimate Food Inspector is defeated and the cheesy food vault is open again.</p>
      <div class="stats-grid">
        <div class="stat-box"><div class="stat-k">Score</div><div id="stScore" class="stat-v">0</div></div>
        <div class="stat-box"><div class="stat-k">Level</div><div id="stLevel" class="stat-v">1</div></div>
        <div class="stat-box"><div class="stat-k">Kills</div><div id="stKills" class="stat-v">0</div></div>
        <div class="stat-box"><div class="stat-k">Fragments</div><div id="stFrags" class="stat-v">0</div></div>
      </div>
      <button id="replayBtn" type="button" class="play-cta">Retry</button>
    </div>
  </div>

  <script>
    (() => {
      'use strict';

      const errBanner = document.getElementById('errBanner');
      const errText = document.getElementById('errText');
      function reportError(msg) {
        errText.textContent = String(msg || 'Unexpected error');
        errBanner.classList.add('show');
      }
      document.getElementById('errClose').addEventListener('click', () => errBanner.classList.remove('show'));
      window.addEventListener('error', (e) => reportError(e.message || e.error));
      window.addEventListener('unhandledrejection', (e) => reportError(e.reason));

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
          pop() { tone(520, 'triangle', 0.08, 0.08, 0, 840); },
          chime() { tone(740, 'sine', 0.09, 0.07, 0, 1080); },
          hit() { tone(190, 'sawtooth', 0.12, 0.08, 0, 95); },
          slam() { tone(140, 'triangle', 0.22, 0.12, 0, 52); },
          levelUp() {
            tone(523.25, 'triangle', 0.14, 0.1, 0);
            tone(659.25, 'triangle', 0.14, 0.1, 0.08);
            tone(783.99, 'sine', 0.24, 0.11, 0.16);
          },
          bossAlert() {
            tone(220, 'sawtooth', 0.2, 0.1, 0);
            tone(165, 'sawtooth', 0.28, 0.11, 0.22);
          },
          win() {
            tone(523.25, 'triangle', 0.14, 0.11, 0);
            tone(659.25, 'triangle', 0.14, 0.11, 0.1);
            tone(783.99, 'triangle', 0.16, 0.11, 0.2);
            tone(1046.5, 'sine', 0.35, 0.13, 0.3);
          },
          toggle() { muted = !muted; return !muted; }
        };
      })();

      const CHUNK_SIZE = 320;

      const ABILITIES = [
        { id: 'orbit', key: '1', name: 'Orbit', title: 'Cheese Orbit Blades', icon: '🍕', desc: 'Spinning pizza wedges slice enemies.', baseCd: 0, kind: 'power' },
        { id: 'shockwave', key: '2', name: 'Wave', title: 'Chaat Shockwave', icon: '🍲', desc: 'Auto-fires tangy splash rings.', baseCd: 4.2, kind: 'power' },
        { id: 'slam', key: '3', name: 'Slam', title: 'Burger Slam', icon: '🍔', desc: 'Auto-fires heavy knockback slams.', baseCd: 5.2, kind: 'power' },
        { id: 'pasta', key: '4', name: 'Pasta', title: 'Pasta Barrage', icon: '🍝', desc: 'Auto-fires homing cheesy pasta.', baseCd: 3.4, kind: 'power' },
        { id: 'magnet', key: '5', name: 'Magnet', title: 'Masala Magnet Nova', icon: '🧲', desc: 'Auto-pulls food & blasts foes.', baseCd: 7.5, kind: 'power' },
        { id: 'meteor', key: '6', name: 'Meteor', title: 'Paneer Meteor Rain', icon: '☄️', desc: 'Auto-drops cheesy meteors.', baseCd: 8.5, kind: 'power' }
      ];

      const DRAFT_PASSIVES = [
        { id: 'maxhp', title: 'Max HP Boost', icon: '❤️', desc: '+25 Max HP & Heal +25 immediately.' },
        { id: 'regen', title: 'Masala Regen', icon: '🌿', desc: '+1.5 HP/s passive regeneration.' }
      ];

      const FRAG_TYPES = [
        { id: 'pizza', label: 'Pizza', color: '#F26522', xp: 8, score: 45 },
        { id: 'chaat', label: 'Chaat', color: '#4CAF50', xp: 7, score: 40 },
        { id: 'burger', label: 'Burger', color: '#FFCA28', xp: 9, score: 50 },
        { id: 'pasta', label: 'Pasta', color: '#EF4444', xp: 8, score: 45 }
      ];

      const INSPECTOR_ROSTER = [
        { name: 'Mini Inspector', hp: 74, speed: 96, r: 23, dmg: 13, accent: '#F26522', score: 180, xpBonus: 1.25 },
        { name: 'Diet Coach', hp: 92, speed: 88, r: 24, dmg: 15, accent: '#38bdf8', score: 210, xpBonus: 1.35 },
        { name: 'Nutrition Auditor', hp: 112, speed: 82, r: 25, dmg: 17, accent: '#facc15', score: 240, xpBonus: 1.45 },
        { name: 'Kale Enforcer', hp: 132, speed: 102, r: 24, dmg: 18, accent: '#22c55e', score: 260, xpBonus: 1.5 }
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

      function hash2(x, y) {
        const n = Math.sin(x * 127.1 + y * 311.7) * 43758.5453123;
        return n - Math.floor(n);
      }

      const state = {
        phase: 'intro',
        siegeDuration: 300,
        siegeLeft: 300,
        kills: 0,
        score: 0,
        fragsCollected: 0,
        level: 1,
        xp: 0,
        xpNeed: 25,
        bonusRegen: 0,
        shake: 0,
        toastTimer: 0,
        orbitAngle: 0,
        spawnEnemyCd: 0.7,
        etaSec: 8 * 60,
        etaRunning: true,
        etaDone: false,
        hpLagPct: 100,
        bossLagPct: 100,
        player: {
          x: 0, y: 0, vx: 0, vy: 0, r: 22,
          hp: 100, maxHp: 100,
          aim: 0, bob: 0, invuln: 0, dashCd: 0, dashTimer: 0, magnetPulse: 0
        },
        abLv: { orbit: 1, shockwave: 0, slam: 0, pasta: 0, magnet: 0, meteor: 0 },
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

      function getRegenRate() {
        const base = state.level >= 3 ? 1.5 + (state.level - 3) * 0.65 : 0;
        return base + state.bonusRegen;
      }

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
          const cls = lv === 0 ? 'locked' : cd <= 0 ? 'ready' : '';
          return `
            <button type="button" class="ability-slot ${cls}" title="${ab.title}: ${ab.desc}">
              <span class="ab-key">${ab.key}</span>
              <span class="ab-lv">${lv > 0 ? 'L' + lv : ''}</span>
              <span class="ab-icon">${ab.icon}</span>
              <span class="ab-name">${ab.name}</span>
              <span class="ab-badge">${lv === 0 ? 'LOCKED' : 'AUTO'}</span>
              ${cd > 0 && lv > 0 && ab.baseCd > 0 ? `<div class="ab-cd">${cd.toFixed(1)}</div>` : ''}
            </button>
          `;
        }).join('');
      }

      function syncHud() {
        document.getElementById('siegeClock').textContent = formatMMSS(state.siegeLeft);
        document.getElementById('killsVal').textContent = state.kills;
        document.getElementById('scoreVal').textContent = state.score;

        const hpPct = Math.max(0, Math.min(100, (state.player.hp / state.player.maxHp) * 100));
        document.getElementById('hpText').textContent = `${Math.max(0, Math.ceil(state.player.hp))} / ${state.player.maxHp}`;
        document.getElementById('hpFill').style.width = `${hpPct}%`;
        document.getElementById('hpLag').style.width = `${Math.max(hpPct, state.hpLagPct)}%`;

        const regen = getRegenRate();
        const badge = document.getElementById('regenBadge');
        if (regen > 0) {
          badge.style.display = 'inline-flex';
          document.getElementById('regenRateVal').textContent = regen.toFixed(1);
        } else {
          badge.style.display = 'none';
        }

        document.getElementById('lvText').textContent = `LV ${state.level}`;
        document.getElementById('xpText').textContent = `${Math.floor(state.xp)} / ${state.xpNeed} XP`;
        document.getElementById('xpFill').style.width = `${Math.min(100, (state.xp / state.xpNeed) * 100)}%`;

        const bb = document.getElementById('bossBanner');
        if (state.boss) {
          bb.classList.add('show');
          const bPct = Math.max(0, Math.min(100, (state.boss.hp / state.boss.maxHp) * 100));
          document.getElementById('bossHpText').textContent = `${Math.max(0, Math.ceil(state.boss.hp))} / ${state.boss.maxHp}`;
          document.getElementById('bossHpFill').style.width = `${bPct}%`;
          document.getElementById('bossHpLag').style.width = `${Math.max(bPct, state.bossLagPct)}%`;
        } else {
          bb.classList.remove('show');
        }
        renderDock();
      }

      function startNewGame(durSec) {
        state.siegeDuration = durSec || state.siegeDuration;
        state.siegeLeft = state.siegeDuration;
        state.kills = 0;
        state.score = 0;
        state.fragsCollected = 0;
        state.level = 1;
        state.xp = 0;
        state.xpNeed = 25;
        state.bonusRegen = 0;
        state.shake = 0;
        state.hpLagPct = 100;
        state.bossLagPct = 100;
        state.player = {
          x: 0, y: 0, vx: 0, vy: 0, r: 22,
          hp: 100, maxHp: 100,
          aim: 0, bob: 0, invuln: 0, dashCd: 0, dashTimer: 0, magnetPulse: 0
        };
        state.abLv = { orbit: 1, shockwave: 0, slam: 0, pasta: 0, magnet: 0, meteor: 0 };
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

        for (let i = 0; i < 6; i++) spawnEnemy();
        showToast('Cheese Orbit Blades active! Defeat broccoli & inspectors for food.');
        syncHud();
        setPhase('playing');
      }

      function dropFoodAtExact(x, y, hpScale = 1, xpBonus = 1) {
        const def = FRAG_TYPES[Math.floor(Math.random() * FRAG_TYPES.length)];
        const levelXpBoost = 1 + (state.level - 1) * 0.14;
        const toughnessBoost = 1 + Math.max(0, hpScale - 1) * 0.65;
        const xpMult = Math.min(3.2, levelXpBoost * toughnessBoost * xpBonus);
        state.fragments.push({
          ...def,
          x,
          y,
          r: 14,
          bob: Math.random() * Math.PI * 2,
          xpMult
        });
      }

      function spawnEnemy() {
        if (state.boss || state.vaultKey) return;
        const inspectorChance = Math.min(0.68, 0.22 + (state.level - 1) * 0.08);
        const isInspector = Math.random() < inspectorChance;
        let def;
        if (isInspector) {
          const unlockedPool = state.level >= 4
            ? INSPECTOR_ROSTER
            : state.level >= 2
              ? INSPECTOR_ROSTER.slice(0, 3)
              : [INSPECTOR_ROSTER[0]];
          const pick = unlockedPool[Math.floor(Math.random() * unlockedPool.length)];
          def = { ...pick, isMiniInspector: true };
        } else {
          def = { name: 'Broccoli', hp: 38, speed: 78, r: 20, dmg: 9, accent: '#22c55e', score: 110, xpBonus: 1, isMiniInspector: false };
        }
        const ang = Math.random() * Math.PI * 2;
        const dist = Math.hypot(vw, vh) * 0.58 + 70;
        const hpScale = 1 + (state.level - 1) * 0.3;
        const dmgScale = 1 + (state.level - 1) * 0.18;
        const spdScale = 1 + Math.min(0.55, (state.level - 1) * 0.04);
        state.enemies.push({
          ...def,
          x: state.player.x + Math.cos(ang) * dist,
          y: state.player.y + Math.sin(ang) * dist,
          hp: def.hp * hpScale,
          maxHp: def.hp * hpScale,
          dmg: def.dmg * dmgScale,
          speed: def.speed * spdScale,
          hpScale,
          hitFlash: 0
        });
      }

      function summonBoss() {
        if (state.boss) return;
        for (const e of state.enemies) {
          state.kills += 1;
          state.score += e.score || 110;
          addParticles(e.x, e.y, e.accent || '#4CAF50', 8);
          dropFoodAtExact(e.x, e.y, e.hpScale || 1, e.xpBonus || 1);
        }
        state.enemies = [];

        const maxHp = 12000 + (state.level - 1) * 1400;
        const ang = Math.random() * Math.PI * 2;
        state.boss = {
          x: state.player.x + Math.cos(ang) * 360,
          y: state.player.y + Math.sin(ang) * 240,
          r: 46,
          hp: maxHp,
          maxHp,
          speed: 96,
          attackCd: 2.1,
          telegraph: null,
          chargeVx: 0,
          chargeVy: 0,
          chargeTimer: 0,
          hitFlash: 0
        };
        state.bossLagPct = 100;
        SFX.bossAlert();
        state.shake = 14;
        showToast('ALERT: Ultimate Food Inspector! Regular zombies cleared.');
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
        state.score += Math.round(dmg * 0.25);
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
      }

      function autoFireAbility(id) {
        const lv = state.abLv[id];
        if (!lv || lv <= 0) return;
        const def = ABILITIES.find((a) => a.id === id);
        if (!def || def.baseCd <= 0) return;
        const p = state.player;
        state.abCd[id] = Math.max(1.2, def.baseCd * (1 - (lv - 1) * 0.09));

        if (id === 'shockwave') {
          const maxR = 135 + lv * 32;
          const dmg = 38 + lv * 18;
          state.rings.push({ x: p.x, y: p.y, r: 18, maxR, color: '#4CAF50', life: 0.45 });
          state.rings.push({ x: p.x, y: p.y, r: 8, maxR: maxR * 0.85, color: '#F26522', life: 0.45 });
          for (const e of state.enemies) {
            if (Math.hypot(e.x - p.x, e.y - p.y) < maxR + e.r) dealDamage(e, dmg, '#4CAF50');
          }
          if (state.boss && Math.hypot(state.boss.x - p.x, state.boss.y - p.y) < maxR + state.boss.r) damageBoss(dmg * 1.15);
        } else if (id === 'slam') {
          const maxR = 155 + lv * 28;
          const dmg = 52 + lv * 22;
          state.shake = Math.max(state.shake, 7);
          state.rings.push({ x: p.x, y: p.y, r: 22, maxR, color: '#FFCA28', life: 0.42 });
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
          firePastaBarrage(2 + lv);
        } else if (id === 'magnet') {
          p.magnetPulse = 1.6;
          state.rings.push({ x: p.x, y: p.y, r: 24, maxR: 260 + lv * 40, color: '#FFCA28', life: 0.55 });
          for (const e of state.enemies) {
            if (Math.hypot(e.x - p.x, e.y - p.y) < 240 + lv * 35) dealDamage(e, 28 + lv * 14, '#FFCA28');
          }
          if (state.boss && Math.hypot(state.boss.x - p.x, state.boss.y - p.y) < 250 + state.boss.r) damageBoss(36 + lv * 16);
        } else if (id === 'meteor') {
          const count = 2 + lv;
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
        }
      }

      function openDraft() {
        setPhase('draft');
        SFX.levelUp();
        const pool = [
          ...ABILITIES.filter((a) => state.abLv[a.id] < 5).map((a) => ({ kind: 'power', ...a })),
          ...DRAFT_PASSIVES.map((p) => ({ kind: 'passive', ...p }))
        ].sort(() => Math.random() - 0.5).slice(0, 3);

        const grid = document.getElementById('draftGrid');
        grid.innerHTML = pool.map((item, idx) => {
          const isNew = item.kind === 'power' && state.abLv[item.id] === 0;
          const badge = item.kind === 'passive' ? 'BOOST' : (isNew ? 'UNLOCK' : `Lv.${state.abLv[item.id]} → Lv.${state.abLv[item.id] + 1}`);
          const badgeBg = item.kind === 'passive' ? '#bae6fd' : (isNew ? '#fed7aa' : '#bbf7d0');
          return `
            <button type="button" class="draft-card" data-kind="${item.kind}" data-id="${item.id}">
              <span class="draft-badge" style="background:${badgeBg};">${badge}</span>
              <div style="font-size:20px;">${item.icon} <span style="font-size:11px;color:var(--orange);font-weight:900;">[${idx + 1}]</span></div>
              <div class="draft-title">${item.title}</div>
              <div class="draft-desc">${item.desc}</div>
            </button>
          `;
        }).join('');

        grid.querySelectorAll('.draft-card').forEach((card) => {
          card.addEventListener('click', () => {
            const kind = card.dataset.kind;
            const id = card.dataset.id;
            if (kind === 'power') {
              const wasLocked = state.abLv[id] === 0;
              state.abLv[id] = Math.min(5, state.abLv[id] + 1);
              if (wasLocked) state.abCd[id] = 0;
              showToast(`${ABILITIES.find((a) => a.id === id).title} → Lv.${state.abLv[id]}!`);
            } else if (id === 'maxhp') {
              state.player.maxHp += 25;
              state.player.hp = Math.min(state.player.maxHp, state.player.hp + 25);
              showToast('Max HP +25 & Healed +25!');
            } else if (id === 'regen') {
              state.bonusRegen += 1.5;
              showToast('Masala Regen +1.5 HP/s!');
            }
            SFX.pop();
            syncHud();
            setPhase('playing');
          });
        });
      }

      function finishGame(victory) {
        document.getElementById('endKicker').textContent = victory ? 'Vault Key Restored!' : 'Siege Fallen';
        document.getElementById('endTitle').textContent = victory ? 'Victory!' : 'Defeated by Diet Zombies';
        document.getElementById('endSub').textContent = victory
          ? 'You defeated the Ultimate Food Inspector and reclaimed the cheesy food storage!'
          : 'Collect more Pizza, Chaat, Burger & Pasta fragments and strike back.';
        document.getElementById('stScore').textContent = state.score;
        document.getElementById('stLevel').textContent = state.level;
        document.getElementById('stKills').textContent = state.kills;
        document.getElementById('stFrags').textContent = state.fragsCollected;
        if (victory) SFX.win();
        setPhase(victory ? 'victory' : 'defeat');
      }

      function drawFoodFragment(f, x, y, scale = 1) {
        ctx.save();
        ctx.translate(x, y);
        ctx.scale(scale, scale);
        ctx.fillStyle = 'rgba(0,0,0,0.34)';
        ctx.beginPath(); ctx.ellipse(0, 14, 13, 5, 0, 0, Math.PI * 2); ctx.fill();

        if (f.id === 'pizza') {
          ctx.rotate(-0.2);
          ctx.beginPath(); ctx.moveTo(0, -16); ctx.lineTo(14, 11); ctx.lineTo(-14, 11); ctx.closePath();
          ctx.fillStyle = '#FFCA28'; ctx.fill(); ctx.lineWidth = 2.2; ctx.strokeStyle = '#7c2d12'; ctx.stroke();
          ctx.strokeStyle = '#F26522'; ctx.lineWidth = 5.5; ctx.lineCap = 'round';
          ctx.beginPath(); ctx.moveTo(-13, 10.5); ctx.lineTo(13, 10.5); ctx.stroke();
        } else if (f.id === 'chaat') {
          ctx.fillStyle = '#d99b4e'; ctx.beginPath(); ctx.arc(0, 1, 13, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = '#4CAF50'; ctx.beginPath(); ctx.arc(0, 0, 9.5, 0, Math.PI * 2); ctx.fill();
        } else if (f.id === 'burger') {
          ctx.fillStyle = '#d97706'; ctx.beginPath(); ctx.roundRect(-13, 5, 26, 6.5, 3); ctx.fill();
          ctx.fillStyle = '#4CAF50'; ctx.beginPath(); ctx.roundRect(-13, -3.5, 26, 4, 2); ctx.fill();
          ctx.fillStyle = '#f59e0b'; ctx.beginPath(); ctx.arc(0, -3.5, 12.5, Math.PI, 0); ctx.closePath(); ctx.fill();
        } else {
          ctx.fillStyle = '#fde68a'; ctx.beginPath(); ctx.ellipse(0, 0, 13, 10, 0.25, 0, Math.PI * 2); ctx.fill();
          ctx.strokeStyle = '#EF4444'; ctx.lineWidth = 2.5;
          ctx.beginPath(); ctx.moveTo(-8, -3); ctx.quadraticCurveTo(0, 6, 8, -2.5); ctx.stroke();
        }
        ctx.restore();
      }

      function drawLogoPlayer(p) {
        const spd = Math.hypot(p.vx, p.vy);
        const bob = Math.sin(p.bob) * (spd > 15 ? 4 : 1.5);
        const tilt = Math.max(-0.22, Math.min(0.22, p.vx * 0.0007));

        ctx.save();
        ctx.translate(p.x, p.y);

        const g = ctx.createRadialGradient(0, 4, 4, 0, 4, p.r + 22);
        g.addColorStop(0, 'rgba(242, 101, 34, 0.35)');
        g.addColorStop(1, 'rgba(242, 101, 34, 0)');
        ctx.fillStyle = g;
        ctx.beginPath(); ctx.arc(0, 4, p.r + 22, 0, Math.PI * 2); ctx.fill();

        ctx.save();
        ctx.rotate(p.aim);
        ctx.fillStyle = '#FFCA28'; ctx.strokeStyle = '#120d0a'; ctx.lineWidth = 1.6;
        ctx.beginPath(); ctx.moveTo(p.r + 20, 0); ctx.lineTo(p.r + 10, -6); ctx.lineTo(p.r + 10, 6); ctx.closePath();
        ctx.fill(); ctx.stroke();
        ctx.restore();

        ctx.fillStyle = 'rgba(0,0,0,0.42)';
        ctx.beginPath(); ctx.ellipse(0, p.r + 5, p.r * 0.9, 7, 0, 0, Math.PI * 2); ctx.fill();

        ctx.translate(0, bob);
        ctx.rotate(tilt);

        ctx.beginPath(); ctx.arc(0, 5, p.r * 0.92, 0, Math.PI * 2);
        ctx.fillStyle = p.invuln > 0 ? '#fecaca' : '#fff8eb'; ctx.fill();
        ctx.lineWidth = 4; ctx.strokeStyle = '#F26522'; ctx.stroke();

        ctx.fillStyle = '#4CAF50'; ctx.strokeStyle = '#120d0a'; ctx.lineWidth = 3.5;
        ctx.beginPath();
        ctx.moveTo(-19, 4);
        ctx.bezierCurveTo(-32, 4, -34, -9, -24, -18);
        ctx.bezierCurveTo(-24, -31, -9, -38, 0, -36);
        ctx.bezierCurveTo(9, -38, 24, -31, 24, -18);
        ctx.bezierCurveTo(34, -9, 32, 4, 19, 4);
        ctx.closePath(); ctx.fill(); ctx.stroke();

        ctx.fillStyle = '#F26522'; ctx.strokeStyle = '#120d0a'; ctx.lineWidth = 1.6;
        ctx.font = '900 29px Georgia, serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
        ctx.fillText('C', 0, 11); ctx.strokeText('C', 0, 11);
        ctx.restore();
      }

      function drawZombie(e) {
        ctx.save();
        ctx.translate(e.x, e.y);

        ctx.fillStyle = 'rgba(0,0,0,0.32)';
        ctx.beginPath(); ctx.ellipse(0, e.r * 0.9, e.r * 0.8, 5, 0, 0, Math.PI * 2); ctx.fill();

        ctx.strokeStyle = '#0d1b0e'; ctx.lineWidth = 2.4;
        if (e.isMiniInspector) {
          ctx.beginPath(); ctx.arc(0, 0, e.r, 0, Math.PI * 2);
          ctx.fillStyle = e.hitFlash > 0 ? '#fecaca' : '#263238';
          ctx.fill();
          ctx.strokeStyle = e.accent || '#EF4444';
          ctx.stroke();

          ctx.fillStyle = e.accent || '#F26522';
          ctx.fillRect(-e.r * 0.58, -e.r * 0.36, e.r * 1.16, e.r * 0.28);

          ctx.fillStyle = '#fff8eb';
          ctx.fillRect(e.r * 0.34, 2, 7, 10);
          ctx.strokeStyle = '#140f0c';
          ctx.lineWidth = 1.4;
          ctx.strokeRect(e.r * 0.34, 2, 7, 10);
        } else {
          ctx.fillStyle = e.hitFlash > 0 ? '#fff' : '#84cc16';
          ctx.fillRect(-5, 3, 10, 13);
          ctx.fillStyle = e.hitFlash > 0 ? '#fff' : '#15803d';
          ctx.beginPath();
          ctx.arc(-9, -4, 10, 0, Math.PI * 2);
          ctx.arc(9, -4, 10, 0, Math.PI * 2);
          ctx.arc(0, -11, 11.5, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
        }

        ctx.fillStyle = '#fef08a';
        ctx.beginPath(); ctx.arc(-5, -3, 2.5, 0, Math.PI * 2); ctx.arc(5, -3, 2.5, 0, Math.PI * 2); ctx.fill();

        if (e.hp < e.maxHp || state.level >= 2) {
          const bw = e.r * 1.6;
          ctx.fillStyle = 'rgba(0,0,0,0.65)';
          ctx.fillRect(-bw * 0.5, -e.r - 12, bw, 5);
          ctx.fillStyle = e.accent || '#22c55e';
          ctx.fillRect(-bw * 0.5, -e.r - 12, bw * Math.max(0, e.hp / e.maxHp), 5);
        }
        ctx.restore();
      }

      function drawUltimateBoss(b) {
        ctx.save();
        ctx.translate(b.x, b.y);

        const pulse = 1 + Math.sin(performance.now() * 0.006) * 0.08;
        ctx.strokeStyle = 'rgba(255, 202, 40, 0.55)';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.arc(0, 0, (b.r + 12) * pulse, 0, Math.PI * 2);
        ctx.stroke();

        ctx.fillStyle = 'rgba(0,0,0,0.45)';
        ctx.beginPath(); ctx.ellipse(0, b.r + 7, b.r * 0.92, 9, 0, 0, Math.PI * 2); ctx.fill();

        ctx.beginPath(); ctx.arc(0, 0, b.r, 0, Math.PI * 2);
        ctx.fillStyle = b.hitFlash > 0 ? '#fecaca' : '#263238';
        ctx.fill();
        ctx.lineWidth = 5;
        ctx.strokeStyle = '#EF4444';
        ctx.stroke();

        ctx.fillStyle = '#F26522';
        ctx.fillRect(-28, -17, 56, 13);

        ctx.fillStyle = '#fff8eb';
        ctx.fillRect(18, 4, 18, 24);
        ctx.strokeStyle = '#140f0c';
        ctx.lineWidth = 2;
        ctx.strokeRect(18, 4, 18, 24);

        ctx.fillStyle = '#FFCA28';
        ctx.beginPath(); ctx.arc(-11, 17, 7, 0, Math.PI * 2); ctx.fill();

        ctx.fillStyle = '#FFCA28';
        ctx.strokeStyle = '#140f0c';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(-22, -b.r - 4);
        ctx.lineTo(-15, -b.r - 20);
        ctx.lineTo(-5, -b.r - 10);
        ctx.lineTo(0, -b.r - 24);
        ctx.lineTo(5, -b.r - 10);
        ctx.lineTo(15, -b.r - 20);
        ctx.lineTo(22, -b.r - 4);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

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
        ctx.translate(rx, ry); ctx.rotate(ang);
        ctx.fillStyle = color; ctx.strokeStyle = '#140f0c'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(14, 0); ctx.lineTo(-9, -8); ctx.lineTo(-9, 8); ctx.closePath();
        ctx.fill(); ctx.stroke();
        ctx.restore();
        ctx.fillStyle = color; ctx.font = '900 10px system-ui'; ctx.textAlign = 'center';
        ctx.fillText(label, rx, ry - 14);
      }

      let lastTime = performance.now();

      function update(dt) {
        if (state.toastTimer > 0) {
          state.toastTimer -= dt;
          if (state.toastTimer <= 0) document.getElementById('toast').classList.remove('show');
        }

        const hpPct = Math.max(0, Math.min(100, (state.player.hp / state.player.maxHp) * 100));
        state.hpLagPct += (hpPct - state.hpLagPct) * Math.min(1, dt * 6);
        if (state.boss) {
          const bPct = Math.max(0, Math.min(100, (state.boss.hp / state.boss.maxHp) * 100));
          state.bossLagPct += (bPct - state.bossLagPct) * Math.min(1, dt * 5);
        }

        if (state.phase !== 'playing') return;

        const p = state.player;
        if (p.invuln > 0) p.invuln -= dt;
        if (p.dashCd > 0) p.dashCd -= dt;
        if (p.dashTimer > 0) p.dashTimer -= dt;
        if (p.magnetPulse > 0) p.magnetPulse -= dt;

        const regen = getRegenRate();
        if (regen > 0 && p.hp < p.maxHp) {
          p.hp = Math.min(p.maxHp, p.hp + regen * dt);
        }

        for (const ab of ABILITIES) {
          if (ab.baseCd <= 0 || state.abLv[ab.id] <= 0) continue;
          state.abCd[ab.id] = Math.max(0, state.abCd[ab.id] - dt);
          if (state.abCd[ab.id] <= 0) autoFireAbility(ab.id);
        }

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

        if (!state.boss && !state.vaultKey) {
          state.siegeLeft = Math.max(0, state.siegeLeft - dt);
          if (state.siegeLeft <= 0) summonBoss();
        }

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
            }
          }
          if (state.boss && Math.hypot(state.boss.x - ox, state.boss.y - oy) < state.boss.r + 16 && state.boss.hitFlash <= 0) {
            damageBoss(16 + state.abLv.orbit * 6);
          }
        }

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
            state.xp += f.xp * (f.xpMult || 1);
            SFX.chime();
            addParticles(f.x, f.y, f.color, 6);
            state.fragments.splice(i, 1);
            if (state.xp >= state.xpNeed) {
              state.xp -= state.xpNeed;
              state.level += 1;
              state.xpNeed = Math.round(state.xpNeed * 1.32);
              state.player.maxHp += 10;
              state.player.hp = Math.min(state.player.maxHp, state.player.hp + 10);
              openDraft();
              return;
            }
          }
        }

        if (!state.boss && !state.vaultKey) {
          state.spawnEnemyCd -= dt;
          if (state.spawnEnemyCd <= 0 && state.enemies.length < 18 + state.level * 2) {
            state.spawnEnemyCd = Math.max(0.42, 1.3 - state.level * 0.07);
            spawnEnemy();
          }
        }
        for (let i = state.enemies.length - 1; i >= 0; i--) {
          const e = state.enemies[i];
          if (e.hitFlash > 0) e.hitFlash -= dt;
          if (e.hp <= 0) {
            const dx = e.x;
            const dy = e.y;
            state.kills += 1;
            state.score += e.score || 110;
            addParticles(dx, dy, e.accent || '#4CAF50', 10);
            dropFoodAtExact(dx, dy, e.hpScale || 1, e.xpBonus || 1);
            state.enemies.splice(i, 1);
            continue;
          }
          const d = Math.hypot(p.x - e.x, p.y - e.y) || 1;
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
              b.attackCd = 3.0;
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

        if (state.vaultKey) {
          state.vaultKey.bob += dt * 4;
          if (Math.hypot(state.vaultKey.x - p.x, state.vaultKey.y - p.y) < state.vaultKey.r + p.r + 12) {
            state.score += 1500;
            finishGame(true);
            return;
          }
        }

        for (let i = state.projectiles.length - 1; i >= 0; i--) {
          const pr = state.projectiles[i];
          const target = state.boss || state.enemies[0];
          if (target) {
            const ang = Math.atan2(target.y - pr.y, target.x - pr.x);
            pr.vx += Math.cos(ang) * 460 * dt;
            pr.vy += Math.sin(ang) * 460 * dt;
          }
          pr.x += pr.vx * dt; pr.y += pr.vy * dt; pr.rot = Math.atan2(pr.vy, pr.vx); pr.life -= dt;
          let hit = false;
          for (const e of state.enemies) {
            if (Math.hypot(e.x - pr.x, e.y - pr.y) < e.r + 12) {
              dealDamage(e, pr.dmg, '#FFCA28');
              addParticles(pr.x, pr.y, '#FFCA28', 6);
              hit = true; break;
            }
          }
          if (!hit && state.boss && Math.hypot(state.boss.x - pr.x, state.boss.y - pr.y) < state.boss.r + 12) {
            damageBoss(pr.dmg); hit = true;
          }
          if (hit || pr.life <= 0) state.projectiles.splice(i, 1);
        }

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

        for (let i = state.rings.length - 1; i >= 0; i--) {
          const rg = state.rings[i];
          rg.r += (rg.maxR - rg.r) * dt * 11; rg.life -= dt;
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

        let sx = 0, sy = 0;
        if (state.shake > 0.2) {
          sx = (Math.random() - 0.5) * state.shake;
          sy = (Math.random() - 0.5) * state.shake;
          state.shake *= 0.84;
        }
        const camX = state.player.x - vw * 0.5 + sx;
        const camY = state.player.y - vh * 0.5 + sy;
        ctx.translate(-camX, -camY);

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
            if (h > 0.7) {
              ctx.fillStyle = 'rgba(242, 101, 34, 0.08)';
              ctx.beginPath(); ctx.arc(x + 90, y + 90, 22, 0, Math.PI * 2); ctx.fill();
            }
          }
        }

        if (state.boss && state.boss.telegraph) {
          const tl = state.boss.telegraph;
          ctx.fillStyle = 'rgba(239, 68, 68, 0.18)'; ctx.strokeStyle = '#EF4444'; ctx.lineWidth = 3;
          ctx.beginPath(); ctx.arc(tl.x, tl.y, tl.r, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        }

        for (const m of state.meteors) {
          ctx.fillStyle = 'rgba(255, 202, 40, 0.16)'; ctx.strokeStyle = '#FFCA28'; ctx.lineWidth = 2.5;
          ctx.setLineDash([6, 5]);
          ctx.beginPath(); ctx.arc(m.x, m.y, m.r, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
          ctx.setLineDash([]);
        }

        for (const rg of state.rings) {
          ctx.globalAlpha = Math.max(0, rg.life * 2);
          ctx.strokeStyle = rg.color; ctx.lineWidth = 5;
          ctx.beginPath(); ctx.arc(rg.x, rg.y, rg.r, 0, Math.PI * 2); ctx.stroke();
        }
        ctx.globalAlpha = 1;

        for (const f of state.fragments) drawFoodFragment(f, f.x, f.y + Math.sin(f.bob) * 3, 1);
        for (const e of state.enemies) drawZombie(e);

        if (state.boss) drawUltimateBoss(state.boss);

        if (state.vaultKey) {
          const k = state.vaultKey;
          const ky = k.y + Math.sin(k.bob) * 7;
          ctx.fillStyle = '#FFCA28'; ctx.strokeStyle = '#140f0c'; ctx.lineWidth = 3;
          ctx.fillRect(k.x - 16, ky - 5, 36, 10); ctx.strokeRect(k.x - 16, ky - 5, 36, 10);
          ctx.beginPath(); ctx.arc(k.x - 18, ky, 10, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        }

        const p = state.player;
        const orbCount = 1 + state.abLv.orbit;
        const orbR = 62 + state.abLv.orbit * 6;
        for (let i = 0; i < orbCount; i++) {
          const a = state.orbitAngle + (Math.PI * 2 * i) / orbCount;
          drawFoodFragment({ id: 'pizza' }, p.x + Math.cos(a) * orbR, p.y + Math.sin(a) * orbR, 0.85);
        }

        for (const pr of state.projectiles) {
          ctx.save(); ctx.translate(pr.x, pr.y); ctx.rotate(pr.rot);
          ctx.strokeStyle = '#fde68a'; ctx.lineWidth = 5; ctx.lineCap = 'round';
          ctx.beginPath(); ctx.moveTo(-10, -2); ctx.quadraticCurveTo(0, 6, 10, -2); ctx.stroke();
          ctx.restore();
        }

        drawLogoPlayer(p);

        for (const pt of state.particles) {
          ctx.globalAlpha = Math.max(0, pt.life); ctx.fillStyle = pt.color;
          ctx.beginPath(); ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2); ctx.fill();
        }
        ctx.globalAlpha = 1;
        ctx.font = '900 13px system-ui'; ctx.textAlign = 'center';
        for (const pop of state.popups) {
          ctx.globalAlpha = Math.max(0, pop.life); ctx.fillStyle = pop.color;
          ctx.fillText(pop.text, pop.x, pop.y);
        }
        ctx.globalAlpha = 1;
        ctx.restore();

        if (state.vaultKey) drawRadar(state.vaultKey.x, state.vaultKey.y, '#FFCA28', 'KEY');
        else if (state.boss) drawRadar(state.boss.x, state.boss.y, '#EF4444', 'BOSS');
        else if (state.fragments.length) drawRadar(state.fragments[0].x, state.fragments[0].y, '#4CAF50', 'FOOD');
      }

      function loop(now) {
        try {
          const dt = Math.min(0.05, (now - lastTime) / 1000);
          lastTime = now;
          update(dt);
          draw();
        } catch (err) {
          reportError(err && err.message ? err.message : err);
        }
        requestAnimationFrame(loop);
      }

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

      const etaPill = document.getElementById('etaPill');
      const etaDisplay = document.getElementById('etaDisplay');
      const etaInput = document.getElementById('etaInput');
      function drawEta() { etaDisplay.textContent = formatMMSS(state.etaSec); }
      etaPill.addEventListener('click', () => {
        etaInput.value = etaDisplay.textContent;
        etaDisplay.style.display = 'none';
        etaInput.style.display = 'inline-block';
        etaInput.focus(); etaInput.select();
      });
      function commitEta() {
        const parts = etaInput.value.trim().split(':');
        let sec = state.etaSec;
        if (parts.length === 2) sec = Math.max(0, (Number(parts[0]) || 0) * 60 + (Number(parts[1]) || 0));
        else if (!Number.isNaN(Number(etaInput.value))) sec = Math.max(0, Number(etaInput.value) * 60);
        state.etaSec = sec; state.etaRunning = sec > 0; state.etaDone = false;
        etaInput.style.display = 'none'; etaDisplay.style.display = 'inline'; drawEta();
      }
      etaInput.addEventListener('blur', commitEta);
      etaInput.addEventListener('keydown', (e) => { if (e.key === 'Enter') commitEta(); });
      setInterval(() => {
        if (!state.etaRunning) return;
        if (state.etaSec > 0) { state.etaSec -= 1; drawEta(); }
        else if (!state.etaDone) {
          state.etaDone = true; state.etaRunning = false;
          etaDisplay.textContent = 'READY'; SFX.win();
          showToast('Your Chaat Puchka order is READY!');
        }
      }, 1000);

      window.addEventListener('resize', resize);
      resize();
      drawEta();
      renderDock();
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
